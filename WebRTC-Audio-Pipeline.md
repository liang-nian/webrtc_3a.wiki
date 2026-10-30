# WebRTC 3A

[中文](WebRTC-3A) · [Home](Home)

Next: [Two-Band QMF](Two-Band-QMF)

## Contents

- [1. Duplex overview](#duplex)
- [2. Capture side: the APM pipeline](#capture)
  - [2.5 Three-band split and merge](#split)
  - [2.6 NS](#ns)
  - [2.7 AEC3](#aec)
- [3. Reverse stream: the AEC reference](#reverse)
- [4. Send side: encode and packetize](#send)
- [5. Receive side: GetAudio produces PCM, then playout](#receive)
- [6. End-to-end data formats](#formats)
- [7. Delay and ordering](#latency)
- [8. Source anchors](#source)

Anyone working on audio algorithms should not miss WebRTC. It is an excellent thing to learn from. I used to think that once the WebRTC AEC and NS algorithms were in hand, the speech front end was in hand. That is far from enough. An algorithm engineer has to hold the whole audio path, especially the engineering tricks along it. This note lays the path out again, together with the algorithms and tricks that sit on it. The version analyzed here is AEC3, NS, and AGC2, at 48 kHz, so that as much of the algorithm as possible stays visible.

<a id="duplex"></a>
## 1. Duplex overview

![Send takes the capture path; receive decodes inside GetAudio, and reverse takes the PCM about to be played](images/apm_fig_duplex.png)

Labels in the figure are Chinese. The upper row, 发送, is send: mic ADC, then APM 3A, Opus encode, and RTP onto the network. The lower row, 接收, is receive: network RTP, decode inside NetEQ `GetAudio`, a decoded 10 ms PCM block, then the loudspeaker DAC. The red arrow is reverse / render, 将播 PCM, the PCM about to be played, taken from that 10 ms block into the APM.

The two streams have to stay distinct:

| Stream | Direction | Role |
|--------|-----------|------|
| **capture** | mic → network | near-end speech; runs the full 3A |
| **reverse / render** | the far reference about to be played, or already played → AEC | **a reference for the AEC only**; it does not run the NS/AGC main path |

Without a reverse reference the AEC cannot cancel echo, or it can only fall back on a much weaker blind estimate.

<a id="capture"></a>
## 2. Capture side: the APM pipeline, expanded

Source entry: `AudioProcessingImpl::ProcessCaptureStreamLocked`.
With everything enabled, mono, and the processing rate at 48 kHz, the main order is:

```
mic PCM
  → §2.1 enter the APM / unify the format
  → §2.2 full-band highpass (optional, usually on)
  → §2.3 capture level pre-adjust (optional)
  → §2.4 AEC3::AnalyzeCapture (saturation detect, full band)
  → §2.5 SplitIntoFrequencyBands          # 480 → 3×160
  → §2.2' split-band highpass (if configured as split-band HPF)
  → §2.6 NS::Analyze
  → §2.7 AEC3::ProcessCapture             # ★ expanded below
  → §2.6' NS::Process                     # ★
  → §2.8 AGC1 (legacy path, optional)
  → §2.5' MergeFrequencyBands             # 3×160 → 480
  → §2.9 AGC2::Process                    # ★
  → §2.10 post-processing / level post-adjust (optional)
  → §2.11 leave the APM → encoder
```

<a id="enter"></a>
### 2.1 Enter the APM / unify the format

| | |
|--|--|
| **Module** | `ProcessStream` → fills `capture_audio` (`AudioBuffer`) |
| **Input** | device PCM: `int16` or `float32`, 48 kHz; 1 channel or stereo |
| **Output** | `float`, planar; **1×480** at a 48 kHz processing rate (stereo may be downmixed first) |
| **Point** | the block length must be an integer number of 10 ms; internally everything is float from here on |

<a id="hpf"></a>
### 2.2 Highpass `HighPassFilter`

| | |
|--|--|
| **Purpose** | remove DC, table rumble, and low-frequency air-conditioning noise; lighten the load on AEC/NS |
| **Input** | full-band `float[C][480]`, or after the split `float[C][3][160]` (chosen by `apply_in_full_band`) |
| **Output** | the same shape |
| **Implementation** | a per-channel IIR highpass; on the Chrome path it is usually **forced on** when AEC is on |
| **With AEC** | if gain or filtering changes ahead of the AEC, the code marks `echo_path_gain_change` and the AEC reconverges faster |

<a id="level"></a>
### 2.3 Capture level pre-adjust `CaptureLevelsAdjuster` (optional)

| | |
|--|--|
| **Input / output** | full-band `float[C][480]` |
| **Sub-functions** | a fixed pre-gain; a simulated analog mic gain (the "system volume" is fed to the AGC that follows) |
| **Side effect** | a jump in the pre-gain → the echo-path-change flag |

<a id="analyze-capture"></a>
### 2.4 AEC3: `AnalyzeCapture` (full band)

| | |
|--|--|
| **Input** | the full-band mic, not yet split: `float[C][480]` |
| **Output** | no PCM rewrite; writes internal state such as whether the mic is saturated |
| **Role** | while saturated, linear filtering is not reliable, and the suppression and adaptation that follow change strategy |

<a id="split"></a>
### 2.5 Three-band split and merge

| | Split `SplitIntoFrequencyBands` | Merge `MergeFrequencyBands` |
|--|--|--|
| **Input** | full-band `float[C][480]` at 48 kHz | split-band `float[C][3][160]` |
| **Output** | `float[C][3][160]` (each band equivalent to 16 kHz, 10 ms) | full-band `float[C][480]` |
| **Filters** | WebRTC `three_band_filter_bank` (analysis) | the matching synthesis |
| **Nominal bands** | about 0–8 / 8–16 / 16–24 kHz | — |

The main AEC3 and NS arithmetic runs in the split-band domain. AGC2 runs on the full band after the merge. The derivation, the worked example, and the sweep for this filter bank are on the [three-band](Three-Band) page. The two-band split at 32 kHz does not use this three-band bank; it is the [QMF](Two-Band-QMF).

<a id="ns"></a>
### 2.6 NS `NoiseSuppressor` (★)

A classical frequency-domain suppressor, not a neural net. The typical sub-steps are:

1. **Analyze**: update the noise-spectrum estimate on the current split-band frame (or on the linear AEC output). Noise is learned in the speech gaps.
2. **Process**: compute a suppression gain per band and multiply it onto the signal.

| | |
|--|--|
| **Input** | split-band audio after the AEC, `float[C][3][160]`; Analyze may also take `linear_aec_output` |
| **Output** | split-band PCM of the same shape |
| **Levels** | config 0–3 (on the order of 6 / 12 / 18 / 21 dB) |
| **Hard ordering constraint** | **it must run after the AEC**. Otherwise echo is learned into the noise model and speech is damaged during double-talk |
| **Side information** | it can hand a speech probability to AGC2 |

<a id="aec"></a>
### 2.7 AEC3 `ProcessCapture` (★; the interior is §2.7.x)

I/O as the APM sees it:

| | |
|--|--|
| **Near-end input** | split-band mic: `float[C][3][160]` |
| **Reference** | the render queue already filled by the §3 reverse stream (also split-band 10 ms frames) |
| **Output** | echo-cancelled split-band `float[C][3][160]` |
| **Optional side output** | `linear_aec_output`: the signal after linear filtering and before nonlinear suppression (for NS Analyze) |
| **External delay hint** | `SetAudioBufferDelay(delay_ms)` → into the delay buffer |

The AEC3 header says it takes **10 ms split-band frames**, then cuts them internally into **64-sample blocks (4 ms per band at 16 kHz)** for the core algorithm. It also absorbs part of the jitter between render and capture API calls.

<a id="aec-clock"></a>
#### 2.7.0 AEC3 clock and data shape

| Level | Block length | Note |
|-------|--------------|------|
| APM / AEC3 frame | 10 ms = **160** samples per band | `FrameBlocker`: 10 ms → several 4 ms blocks |
| AEC3 block | **64** samples per band at 16 kHz = **4 ms** | `kBlockSize`; the FFT is often 128 points, including overlap |
| Full-band equivalent | 10 ms at 48 kHz is 480 samples; each 4 ms is about 192 full-band samples | only to keep a sense of time |

One `ProcessCapture(10 ms)` loops over about **2 to 3** blocks of 4 ms (160/64).

<a id="aec-structure"></a>
#### 2.7.1 Overall structure

```
AnalyzeRender (playout thread, may run concurrently)
  └─ split-band 10 ms render frame → SwapQueue → taken on the capture side

ProcessCapture (capture thread), each 4 ms block:
  ├─ RenderDelayBuffer::Insert / PrepareCaptureProcessing
  ├─ RenderDelayController (+ EchoPathDelayEstimator)   # delay estimate and alignment
  ├─ BlockProcessor
  │    └─ EchoRemover
  │         ├─ Subtractor          # linear adaptive filter + subtraction
  │         ├─ AecState            # convergence / double-talk / path change
  │         ├─ ResidualEchoEstimator
  │         ├─ SuppressionGain + SuppressionFilter   # residual suppression
  │         └─ ComfortNoiseGenerator
  └─ BlockFramer: pack blocks back into a 10 ms split-band frame
```

<a id="aec-queue"></a>
#### 2.7.2 Render reference queue and API jitter

| | |
|--|--|
| **Modules** | `AnalyzeRender` + `SwapQueue` + `ApiCallJitterMetrics` |
| **Input** | reverse split-band frames: `float[C_r][3][160]` |
| **Output** | no application PCM; several frames of render history in the queue |
| **Role** | when the playout thread and the capture thread are not locked, the queue absorbs **API call skew**. Overload and underrun are reported as `RenderOverrun` / `Underrun` |

<a id="aec-delay"></a>
#### 2.7.3 Delay estimation and alignment

Echo is a delayed copy of render after "playout buffer + DAC + room + ADC + capture buffer". If the alignment is wrong, no amount of linear filter length will converge.

| Submodule | Job | Input → output |
|-----------|-----|----------------|
| **External hint** | `SetAudioBufferDelay(ms)` | the playout-to-capture buffer difference measured by the host (ms) → written into the delay buffer |
| **`EchoPathDelayEstimator`** | after downsampling, a **matched-filter** correlation estimates the echo-path lag | downsampled render + capture → a sample-level delay estimate |
| **`RenderDelayController`** | turns the estimate into a buffer delay in blocks, with **hysteresis** so it does not jump; it can also detect clock drift | estimate → `DelayEstimate` (blocks) |
| **`RenderDelayBuffer`** | a ring of render blocks; `AlignFromDelay` / `AlignFromExternalDelay` pull out the aligned reference | raw render history → aligned `RenderBuffer` + `DownsampledRenderBuffer` |

| Data shape (conceptual) | |
|--|--|
| **Input** | the current capture block, `float[C][3][64]`; the render history queue |
| **Aligned output** | the render block aligned to the same instant as capture, plus the spectrum buffer, for the Subtractor |
| **Delay** | when the alignment is unstable, ERLE does not come up |

<a id="aec-linear"></a>
#### 2.7.4 Linear echo cancellation, `Subtractor` (adaptive filtering)

| | |
|--|--|
| **Form** | a partitioned-block frequency-domain adaptive FIR (PBFDAF; this is the same algorithm as the [partitioned frequency-domain FxLMS](https://github.com/liang-nian/anc/wiki/Partitioned-Frequency-Domain-FxLMS) in the anc notes). Frequency-domain multiply-adds replace a long time-domain convolution |
| **Input** | the aligned render spectrum, plus the near-end capture block / spectrum |
| **Output** | the echo estimate $\hat y$; the error $e = d - \hat y$ (time or frequency domain); a linear output can be written out |
| **Update** | the step size is adjusted from ERLE, double-talk, saturation, and similar state. During double-talk the update slows or freezes, so near-end speech is not learned into the filter |

Main files: `subtractor.cc`, `adaptive_fir_filter*.cc`.

<a id="aec-state"></a>
#### 2.7.5 State machine `AecState`

| What it watches | What it is for |
|-----------------|----------------|
| Filter convergence / divergence | whether to trust the linear output, and how hard to suppress |
| Echo-path change | a person moving, or a Bluetooth route switch → readapt faster, or reset part of the state |
| Double-talk tendency | together with render/capture coherence and energy ratios, it constrains adaptation and suppression |
| Transparent mode and similar | when there is almost no echo, process less, and damage the near end less |

<a id="aec-suppress"></a>
#### 2.7.6 Residual echo suppression (nonlinear)

What the linear filter cannot remove (a nonlinear loudspeaker, model error, the tail) goes to suppression:

| Submodule | Job | I/O |
|-----------|-----|-----|
| **`ResidualEchoEstimator`** | estimate residual echo power per bin | linear error, render analysis, state → $\hat E_r(f)$ |
| **`SuppressionGain`** | a gain per bin (also audibility, masking, saturation, and how fast the gain may move) | near-end power, residual echo power, comfort-noise power → $G(f)$, and a high-band scalar gain |
| **`SuppressionFilter`** | multiply the gain onto the error spectrum, then IFFT | spectrum → time-domain block |

Too much suppression → half-duplex, a hollow sound. Too little → echo leaks. How aggressive it is is usually calibrated from the linear-stage ERLE.

<a id="aec-cn"></a>
#### 2.7.7 Comfort noise `ComfortNoiseGenerator`

| | |
|--|--|
| **Input** | a spectrum that suppression may have hollowed out; a noise-spectrum estimate |
| **Output** | synthetic noise filled back in, close to the room floor |
| **Purpose** | avoid "suppression, then a vacuum"; the result sounds more natural |

<a id="aec-metrics"></a>
#### 2.7.8 Metrics (outputs)

`GetMetrics()` commonly reports `echo_return_loss`, `echo_return_loss_enhancement` (ERLE), and `delay_ms`. When debugging: ERLE staying very low means alignment or the linear filter has not converged; `delay_ms` jumping around means the delay estimate is unstable.

<a id="agc1"></a>
### 2.8 AGC1 (legacy path, optional)

| | |
|--|--|
| **Modules** | `AgcManagerDirect` + `GainControl` (analog plus digital compression) |
| **Input** | split-band analyze / process, before the merge |
| **Output** | changes the digital compression gain; may recommend a system analog mic volume |
| **Status** | new configs default to AGC2. If both are on, the config mutual-exclusion logic has to be checked |

<a id="agc2"></a>
### 2.9 AGC2 `GainController2` (★)

Full-band processing after the merge. Internally it splits again:

| Block | Role | Input → output |
|-------|------|----------------|
| **Input volume controller** (optional) | recommend or adjust the system capture volume from the level | full-band frame + current mic volume → recommended volume |
| **Adaptive digital** | adaptive gain, pulling speech toward a target loudness | `float[C][480]` → the same shape, gained |
| **Limiter** | prevent clipping | the same shape |
| **VAD / speech probability** | built in when there is no NS; reused when NS is present | controls how fast the adaptation moves |

| External | |
|--|--|
| **Input** | merged full band `float[C][480]` at 48 kHz |
| **Output** | the same shape |

<a id="post"></a>
### 2.10 Post-processing (optional)

| Module | I/O | Role |
|--------|-----|------|
| `post_filter` | full band, 480 | experimental filtering |
| `capture_post_processor` | full band, 480 | processing injected from outside |
| `CaptureLevelsAdjuster` post-gain | full band, 480 | a fixed post-gain |

<a id="leave"></a>
### 2.11 Leave the APM → encoder

| | |
|--|--|
| **Output** | clean near-end PCM: `float` or `int16`, 48 kHz, **480 samples / 10 ms** |
| **Aggregation** | the encoder side often gathers another frame into **960 samples / 20 ms** for Opus |

<a id="reverse"></a>
## 3. Reverse stream: the AEC reference (render / reverse)

The reference is the **10 ms PCM** block in §1: the output of `GetAudio`, the same buffer that is about to go to the loudspeaker. After it enters the APM:

`ProcessReverseStream` / `AnalyzeReverseStream` → Split (if not already split) → `AEC3::AnalyzeRender` → the render queue (§2.7.2). See §5.

| Step | Input | Output |
|------|-------|--------|
| PCM after decode / mix | 48 kHz, the same processing rate as capture; 10 ms × 480 per channel | the same buffer that goes to the DAC |
| Enter APM reverse | the same PCM | a render `AudioBuffer` |
| Split | full band, 480 | `float[C][3][160]` |
| `AnalyzeRender` | the split-band frame | pushed into the AEC3 reference queue (**no "cleaned reverse PCM" is returned to the application**) |

**Timing**: the reverse call should stay close to what is actually being played. The delay relative to capture is locked jointly by the external millisecond hint in §2.7.3 and the internal matched filter. With no reverse stream, the AEC3 linear arm has no reference, which is the same as having it off.

<a id="send"></a>
## 4. Send side: encode and packetize (after the APM)

<a id="opus-enc"></a>
### 4.1 Opus encode

| | |
|--|--|
| **Input** | 48 kHz PCM, commonly **20 ms = 960 samples per channel** (`int16` / `float`) |
| **Output** | an Opus compressed frame (variable-length bytes); the internal clock is still 48 kHz |
| **Usual config** | bitrate depends on the scene; in-band FEC (LBRR) and DTX may be on |

<a id="rtp"></a>
### 4.2 RTP packetization

| | |
|--|--|
| **Input** | the Opus payload |
| **Output** | an RTP packet (RFC 3550 + Opus payload RFC 7587): sequence number, timestamp, SSRC, optional RED |
| **Clock** | Opus/RTP timestamps are usually counted at 48 kHz |

<a id="receive"></a>
## 5. Receive side: GetAudio produces PCM, then playout

![GetAudio decodes inside NetEQ; the PCM at the exit goes to both the loudspeaker and the APM](images/apm_fig_decode.png)

Labels in the figure are Chinese. Network RTP enters NetEQ. Inside that box, `InsertPacket` writes into the jitter buffer (抖动缓冲). `GetAudio` runs every 10 ms: Opus decode when a packet is present (有包), PLC when one is missing (丢包). The `AudioFrame` below is 48 kHz PCM, 10 ms, 480 samples. It splits to the loudspeaker DAC (扬声器 DAC) and to `APM ProcessReverseStream`. The note under the APM box, 同一缓冲，供 AEC3::AnalyzeRender, means the same buffer is the reference for `AEC3::AnalyzeRender`.

`InsertPacket` puts the RTP payload into NetEQ's jitter buffer. The playout thread calls `GetAudio` every 10 ms: when a packet is present, Opus is decoded inside that call; when a packet is missing, PLC runs. The returned `AudioFrame` is 48 kHz PCM (480 samples when mono). That PCM goes to the loudspeaker, and the same buffer is handed to `ProcessReverseStream` as the §3 reverse reference.

NetEQ also keeps the jitter buffer and conceals lost packets, works with FEC/NACK, and can take part in audio-video sync. The receive side does not run the capture 3A again (the far end has already processed it). This end pulls the stream, plays it, and supplies the reference for the local AEC.

<a id="formats"></a>
## 6. End-to-end data formats (48 kHz, mono)

| Stage | Typical block | Format | Samples per block |
|-------|---------------|--------|-------------------|
| Mic capture | driver-dependent | `int16` / `float` PCM | an integer multiple of at least 480 |
| APM in / out | 10 ms | `AudioBuffer` float | **480** |
| APM split bands | 10 ms | 3-band float | **3×160** |
| AEC3 block | 4 ms | float per band | **64** (16 kHz band rate) |
| AEC reference | 10 ms | float PCM → render queue | **480** → split to **3×160** |
| Opus encode | 20 ms | PCM → Opus bytes | **960** |
| RTP | 1 packet | Opus + RTP header | — |
| NetEQ pull | 10 ms | PCM | **480** |
| Loudspeaker | device buffer | PCM | device-dependent |

In stereo each channel has its own 480/960. The APM often downmixes to mono before the AEC (multi-channel capture is a config option).

<a id="latency"></a>
## 7. Delay and ordering

1. **The order cannot be shuffled**: highpass → AEC → NS → AGC. NS ahead of the AEC learns echo into the noise model. AGC ahead of the AEC changes the echo-path gain.
2. **APM 10 ms vs Opus 20 ms**: processing is in 10 ms. Encoding often frames at 20 ms, which adds another 10 ms of framing delay.
3. **Reverse delay**: Bluetooth and USB sound-card buffers move around a lot. When `stream_delay_ms` is wrong, both double-talk and residual echo get worse.
4. **Mouth to ear**: capture + APM + Opus 20 ms + network + NetEQ pulling the stream for playout. The NetEQ buffer grows with the network, and that is one of the main reasons a call sounds muffled or slow.

<a id="source"></a>
## 8. Source anchors (libwebrtc)

| Component | Path (relative to the WebRTC source root) |
|-----------|-------------------------------------------|
| APM main loop | `modules/audio_processing/audio_processing_impl.cc` → `ProcessCaptureStreamLocked` |
| Split-band buffer | `modules/audio_processing/audio_buffer.cc` |
| Three-band split | `modules/audio_processing/three_band_filter_bank.*` |
| AEC3 entry | `modules/audio_processing/aec3/echo_canceller3.*`, `modules/audio_processing/aec3/block_processor.*` |
| Delay alignment | `modules/audio_processing/aec3/render_delay_buffer.*`, `modules/audio_processing/aec3/render_delay_controller.*`, `modules/audio_processing/aec3/echo_path_delay_estimator.*` |
| Linear filter | `modules/audio_processing/aec3/subtractor.*`, `modules/audio_processing/aec3/adaptive_fir_filter*.*` |
| State / suppression | `modules/audio_processing/aec3/aec_state.*`, `modules/audio_processing/aec3/suppression_gain.*`, `modules/audio_processing/aec3/suppression_filter.*`, `modules/audio_processing/aec3/residual_echo_estimator.*` |
| Comfort noise | `modules/audio_processing/aec3/comfort_noise_generator.*` |
| NS | `modules/audio_processing/ns/` |
| AGC2 | `modules/audio_processing/agc2/` |
| NetEQ | `modules/audio_coding/neteq/` |

Config entry: `AudioProcessing::Config` in `api/audio/audio_processing.h`. The fine AEC3 parameters are in `api/audio/echo_canceller3_config.h`.
