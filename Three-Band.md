# Three-Band Split

[中文](三分频) · [Home](Home)

Previous: [Two-Band QMF](Two-Band-QMF)

## Contents

- [1. Signal model](#model)
  - [1.1 Cosine-modulated bandpass filters](#cosine)
  - [1.2 Folding the upsampling and downsampling](#polyphase)
  - [1.3 Coefficients and the frequency response](#response)
- [2. Worked example](#example)
- [3. Simulation](#simulation)
  - [3.1 Code and the formulas it implements](#simulation-api)
  - [3.2 Simulation setup](#simulation-design)
  - [3.3 Simulation results](#simulation-results)
- [4. Notes](#notes)
  - [4.1 Performance and arithmetic](#note-1)
  - [4.2 Aliasing fold of the three-phase downsample](#note-2)

As the [two-band QMF](Two-Band-QMF) page says, at 48 kHz WebRTC splits a 10 ms full-band block into three bands. The entry is `modules/audio_processing/three_band_filter_bank`. The full band is 480 samples. After analysis each band has 160 samples, and the band rate is 16 kHz.

The derivations below follow my own simplified reading. They may not be fully rigorous.

**Symbols used throughout**

![Symbol table](images/band3_fig_symbols.png)

The figure is a table. The columns are 符号 (symbol) and 含义 (meaning). In order, the rows are: $n,m$, full-band / subband time index; $k$, prototype tap, $k=0,\ldots,47$; $b$, band index, $b=0,1,2$; $\ell$, alias branch, $\ell=1,2$; $f_s$, full-band sample rate; $x(n)$, $X(z)$, the full-band input and its $z$ transform; $\hat x(n)$, $\hat X(z)$, the full-band output after the synthesis bands are summed; $M$, the number of bands, here $M=3$, also the downsampling / upsampling factor; $p(k)$, the lowpass prototype; $c_b(k)$, the cosine modulation of band $b$; $h_b(k)$, $H_b(z)$, the analysis filter of band $b$; $F_b(z)$, the synthesis filter, $F_b=3H_b$; $W$, $e^{-j2\pi/3}$; $T(z)$, the distortion function; $A_\ell(z)$, the aliasing function of order $\ell$; $\rho$, the downsampling phase, `downsampling_index` / `upsampling_index` in the code; $q$, the tap index at a fixed $\rho$, $q=0,\ldots,15$; $\sigma$, the fine phase, `in_shift`, $\sigma=0,1,2,3$; $\kappa$, the index of the 4 taps, $\kappa=0,1,2,3$; $r=3\sigma+\rho$, the remainder of $k$ divided by 12; $g_r(m)$, the short-FIR output for remainder $r$ on the analysis side; $w_r(\ell)$, the cosine-weighted sum of the three bands for remainder $r$ on the synthesis side; $y_b(m)$, band $b$ from analysis; $s_b(m)$, the subband passed to synthesis, equal to $y_b$ on an idle run.

<a id="model"></a>
## 1. Signal model

The prototype of three-band analysis and synthesis is the same as the two-band case. The input goes through 3 bandpass analysis filters, then downsampling, then subband processing, then upsampling, then 3 bandpass synthesis filters, and the bands are summed to form the output.

Two questions matter: how to design the three-band filter bank, and how to design the downsampling and upsampling. The derivation below follows the WebRTC code and the parameters it uses.

<a id="cosine"></a>
### 1.1 Cosine-modulated bandpass filters

The ideal frequency response of a three-band bandpass is a lowpass shifted in frequency. A shift in frequency is modulation in time. The shift is a convolution of the filter with a complex tone, which in time is the filter multiplied by a harmonic, a cosine modulation.

The number of bands is $M=3$. The lowpass prototype $p(k)$ has length 48, $k=0,\ldots,47$. The analysis filter of band $b$ is the prototype times a cosine:

$$
h_b(k)=p(k)\\,c_b(k),\qquad
c_b(k)=2\cos\Big(\frac{2\pi k(2b+1)}{12}\Big),\qquad
b=0,1,2.
$$

The cosine is centered at $(2b+1)f_s/12$. At $f_s=48\\,\mathrm{kHz}$ that is 4 / 12 / 20 kHz, and the nominal passbands are 0–8 / 8–16 / 16–24 kHz. The synthesis filters follow the same idea as the QMF: the same taps, multiplied by the sampling factor 3,

$$
F_b(z)=3H_b(z).
$$

In the code this 3 is `kUpsamplingScaling = kSubSampling`.

On an idle run, when the subbands are passed back unchanged, the output is the distortion plus two alias terms. $W=e^{-j 2\pi/3}$,

$$
\begin{aligned}
T(z)
&=\frac{1}{3}\sum_{b=0}^{2}F_b(z)\\,H_b(z),\\\\[4pt]
A_{\ell}(z)
&=\frac{1}{3}\sum_{b=0}^{2}F_b(z)\\,H_b(z W^{\ell}),\qquad \ell=1,2,\\\\[4pt]
\hat X(z)
&=T(z)\\,X(z)+A_1(z)\\,X(z W)+A_2(z)\\,X(z W^{2}).
\end{aligned}
$$

$X(zW)$ and $X(zW^2)$ are shifts by $f_s/3$ and $2f_s/3$, which at 48 kHz are 16 kHz and 32 kHz. Substitute $F_b=3H_b$. The $1/3$ and the 3 cancel:

$$
T(z)=\sum_{b=0}^{2}H_b(z)^2,\qquad
A_{\ell}(z)=\sum_{b=0}^{2}H_b(z)\\,H_b(z W^{\ell}).
$$

The implementation comment says the modulation is close to the heterodyned filter bank in Harris, *Multirate Signal Processing for Communication Systems*.

<a id="polyphase"></a>
### 1.2 Folding the upsampling and downsampling

The WebRTC three-band upsampling and downsampling is still a polyphase filter bank. Looking at the code, the basic unit of each calculation is 4 samples. A plain polyphase of factor 3 would have a unit of $48/3=16$ samples. What WebRTC does is use the period of the cosine modulation, pull that modulation out, and reuse the result. The cosine has period 12. After a split into 3, the processing unit is 4 samples, which lines up with that period.

Full-band convolution, then downsample by 3:

$$
v_b(m)=\sum_{k=0}^{47} p(k)\\,c_b(k)\\,x(3m-k).
$$

The code takes $(h_b*x)(3m+2)$, a shift of 2 full-band samples relative to the sum above. The same delay on every band leaves $|T|$ and $|A_\ell|$ unchanged.

Split the taps by the downsampling phase, $k=3q+\rho$, $\rho=0,1,2$, $q=0,\ldots,15$:

$$
v_b(m)
=\sum_{\rho=0}^{2}\sum_{q=0}^{15}
p(3q+\rho)\\,c_b(3q+\rho)\\,x\big(3(m-q)-\rho\big).
$$

$c_b(k)$ has period 12 in $k$. At a fixed $\rho$, increasing $q$ by 4 increases the index by 12, and the cosine returns to the same value, so the period in $q$ is 4. Split again, $q=4\kappa+\sigma$, $r=3\sigma+\rho$:

- $\rho$: the downsampling phase, `downsampling_index` in the code.
- $\sigma=0,1,2,3$: the fine phase, `in_shift` in the code.
- $\kappa=0,1,2,3$: the 4 taps on that fine phase.
- $r=3\sigma+\rho$: this is $k \bmod 12$. In the code, `index = downsampling_index + in_shift * 3`.

The cosine depends only on $r$, so the inner sum does not depend on the band and can be pulled out:

$$
g_r(m)=\sum_{\kappa=0}^{3} p(12\kappa+r)\\,x(3m-12\kappa-r),\qquad
v_b(m)=\sum_{r=0}^{11} c_b(r)\\,g_r(m).
$$

At $r=3$ and $r=9$ the cosine of every band is 0, so those two branches are not computed. Of the 48 taps, 10 groups of 4 coefficients $p(12\kappa+r)$ remain. `kFilterCoeffs` stores those taps. `kDctModulation` stores the matching $c_b(r)$.

The subsequence read by analysis is

$$
\texttt{in}[2-\rho+3k],\qquad k=0,\ldots,159.
$$

$\rho=0$ reads $2,5,8,\ldots$, $\rho=1$ reads $1,4,7,\ldots$, and $\rho=2$ reads $0,3,6,\ldots$. `FilterCore` runs a 4-tap filter of stride `kStride = 4` on that band-rate sequence, and `in_shift` selects the fine phase. The state length is `kMemorySize = 4\times 4-1 = 15`. At the end of each frame the last 15 samples of that subsequence are kept.

Synthesis first adds the three bands with one row of the cosine, then runs the same short FIR that analysis used, then multiplies by 3 and writes the full band. The band sequence $s_b(m)$ is an idle run, so $s_b(m)=y_b(m)$. For each remainder $r$,

$$
w_r(\ell)=\sum_{b=0}^{2} c_b(r)\\,s_b(\ell).
$$

$r=3,9$ are still skipped. The filter output is written back by phase $\rho$:

$$
\hat x(\rho+3k)\ \text{accumulates}\ 3\\,(\text{the filter outputs of each fine phase of this phase}).
$$

The code order is: `upsampling_index` is $\rho$, `in_shift` is $\sigma$, form $w_r$ first, then `FilterCore`, then

$$
\texttt{out}[\rho+3k]\mathrel{+}=3\cdot\texttt{out\\_subsampled}[k].
$$

<a id="response"></a>
### 1.3 Coefficients and the frequency response

The principle and the trick are in place. What remains is how well analysis and synthesis reconstruct. The prototype in the implementation comment is generated by these lines. $N=3\times 4\times 4-1=47$,

```text
h = fir1(N, 1 / (2 * kNumBands), kaiser(N + 1, 3.5));
reshape(h, 12, 4);
```

The cutoff of `fir1` is $1/6$ of Nyquist. At 48 kHz, Nyquist is 24 kHz, so the cutoff is 4 kHz. The Kaiser $\alpha$ is 3.5, which the comment uses to push the stopband to 40 dB. After `reshape`, rows 3 and 9 are all zeros and are dropped. The remaining 10 rows are `kFilterCoeffs`.

The header states the prototype figures: passband ripple 0.3 dB, passband edge 0.147 (7 kHz at 48 kHz), stopband attenuation 40 dB, stopband edge 0.192 (9.2 kHz at 48 kHz), linear phase. The one-sided delay is counted as

$$
kNumBands \times kSparsity \times kFilterSize / 2 = 24
$$

samples, which is 0.5 ms at 48 kHz.

The frequency response of $p(k)c_b(k)$ is plotted below. The analysis passband sits on 0 dB, and the crossovers are near 8 kHz and 16 kHz. Synthesis is the same curve plus $20\log_{10} 3\approx 9.54\\,\mathrm{dB}$.

![Analysis filters and synthesis filters](images/band3_fig_filters.png)

Titles and axis labels in the figure are Chinese. The title is 三分频滤波器 ($f_s=48\\,\mathrm{kHz}$), the three-band filters. The upper panel, 分析 $|H_b|$, is the analysis magnitude. The lower panel, 综合 $|F_b|=|3H_b|$, is the synthesis magnitude. Blue is 低带 (low band), orange is 中带 (middle band), green is 高带 (high band). The horizontal axis is 频率 / kHz, frequency in kHz, and the vertical axis is 幅度 / dB, magnitude in dB.

Next, $T=\sum_b H_b^2$ and $A_\ell=\sum_b H_b(z)H_b(zW^\ell)$ on the unit circle. $|T|$ runs from about $-7.2\\,\mathrm{dB}$ to about $+0.2\\,\mathrm{dB}$, with dips at the two crossover frequencies. The peak of $|A_\ell|$ is about $-6.0\\,\mathrm{dB}$, also near 8 kHz and 16 kHz.

![Distortion and aliasing](images/band3_fig_TA.png)

The title is 空跑失真 $|T|$ 与混叠 $|A_\ell|$, idle-run distortion $|T|$ and aliasing $|A_\ell|$. Blue is $|T|$, orange is $|A_1|$, green is $|A_2|$.

The aliasing at the crossovers is still severe. The design, as written, cares about how the passbands are built, and does not separately push the aliasing and the reconstruction error down.

<a id="example"></a>
## 2. Worked example

The cosines can be done by hand. $c_b(0)=2$. At $k=1$:

$$
\begin{aligned}
c_0(1)&=2\cos(\pi/6)=\sqrt{3},\\\\
c_1(1)&=2\cos(\pi/2)=0,\\\\
c_2(1)&=2\cos(5\pi/6)=-\sqrt{3}.
\end{aligned}
$$

At $k=2$:

$$
\begin{aligned}
c_0(2)&=2\cos(\pi/3)=1,\\\\
c_1(2)&=2\cos(\pi)=-2,\\\\
c_2(2)&=2\cos(5\pi/3)=1.
\end{aligned}
$$

These three rows are the first three rows of `kDctModulation`: $\\{2,2,2\\}$, $\\{\sqrt{3},0,-\sqrt{3}\\}$, $\\{1,-2,1\\}$. At $k=3$ and $k=9$:

$$
c_b(3)=2\cos\Big(\frac{\pi(2b+1)}{2}\Big)=0,\qquad
c_b(9)=2\cos\Big(\frac{3\pi(2b+1)}{2}\Big)=0.
$$

So the table has no rows $r=3,9$.

Now an all-ones input, and the sample at time 0 from a zero state. With the state at 0, every branch with `in_shift` $>0$ only multiplies old state at time 0, and that contribution is 0. What remains is $\sigma=0$ and $\rho=0,1,2$. At time 0, `FilterCore` on each of those is the first sample of the subsequence times the first tap of that row. For an all-ones input that first sample is 1, so

$$
y_b(0)=\sum_{\rho=0}^{2} c_b(\rho)\\,p(\rho).
$$

The three taps are column 0 of the first three rows of `kFilterCoeffs`:

$$
p(0)=-0.00047749,\quad
p(1)=-0.00173287,\quad
p(2)=-0.00304815.
$$

For the middle band $c_1(1)=0$, so only two terms remain:

$$
\begin{aligned}
y_1(0)
&=2p(0)-2p(2)\\\\
&=2(-0.00047749)-2(-0.00304815)\\\\
&=0.00514132.
\end{aligned}
$$

The low band and the high band also take $\sqrt{3}\\,p(1)$:

$$
\begin{aligned}
y_0(0)&=2p(0)+\sqrt{3}\\,p(1)+p(2)=-0.00700455,\\\\
y_2(0)&=2p(0)-\sqrt{3}\\,p(1)+p(2)=-0.00100171.
\end{aligned}
$$

`band3_chirp` calls `Analysis` on the first all-ones frame, and the printed `ones0` is these three numbers. The filter state is still 0. This is sample 0 just after startup.

<a id="simulation"></a>
## 3. Simulation

Taken from `modules/audio_processing/three_band_filter_bank.cc` and placed in `band3/`. `RTC_DCHECK` is replaced by `assert`. The WebRTC sources are still the place to read the code. The repository https://github.com/liang-nian/webrtc_3a.git is here for the notes.

<a id="simulation-api"></a>
### 3.1 Code and the formulas it implements

`FilterCore` is a 4-tap FIR of stride 4. `in_shift` decides which fine phase of the subsequence is multiplied by `filter[0]`. After 160 output samples are written, the last 15 input samples are copied into `state`.

`Analysis` takes `in[2-ρ+3k]` for $\rho=0,1,2$. For each $\sigma$ it computes $r=\rho+3\sigma$, skips $r=3$ and $r=9$, filters the rest with row $r$ of the taps and the matching row of `kDctModulation`, and accumulates into the three bands:

$$
y_b(n)\mathrel{+}=c_b(r)\\,g_r(n).
$$

`Synthesis` first forms $w_r(n)=\sum_b c_b(r)\\,s_b(n)$ for the same $r$, filters, multiplies by 3, and adds into `out[ρ+3k]`. Analysis state and synthesis state are stored separately, 10 branches of 15 samples each. At 48 kHz, `SplittingFilter` holds one `ThreeBandFilterBank` per channel, and analysis and synthesis go through the same object.

<a id="simulation-design"></a>
### 3.2 Simulation setup

The sample rate is $f_s=48\\,\mathrm{kHz}$, the duration is $1\\,\mathrm{s}$, and the amplitude is $0.8$. The frequency rises linearly from $100\\,\mathrm{Hz}$ to $23\\,\mathrm{kHz}$. `sim/band3/band3_chirp.cc` frames the signal at 10 ms (480 samples), calls `Analysis`, sends the three bands back unchanged, then calls `Synthesis`. The state is kept across frames. The STFT, the filters, and $T$, $A_\ell$ are drawn by `sim/band3/plot_chirp_stft.py`.

<a id="simulation-results"></a>
### 3.3 Simulation results

The figure is the STFT of the input and of the idle-run output. The color scale is $[-80,0]\\,\mathrm{dB}$. Besides the ridge that follows the input, the output has ridges folded back from $f_s/3$ and $2f_s/3$, crossing near 8 kHz. That is the same thing as the peaks of $|A_\ell|$ at 8 kHz and 16 kHz in the previous section.

![Linear-sweep input and output STFT](images/band3_fig_chirp_stft.png)

Titles and axis labels in the figure are Chinese. The title is 三分频空跑：线性扫频输入 / 输出 STFT ($f_s=48\\,\mathrm{kHz}$), an idle three-band run, input and output STFT of a linear sweep. The upper panel, 输入, is the input. The lower panel, 输出（空跑重建）, is the output of the idle reconstruction. The horizontal axis is 时间 / s, time in seconds, and the vertical axis is 频率 / kHz, frequency in kHz. The color bar is in dB.

After the output is shifted relative to the input, the lag of least error energy is 46 samples. The signal-to-noise ratio of this sweep at that lag is $9.95\\,\mathrm{dB}$. The peak of the impulse response is also at sample 46. The "about 9.5 dB" in the header is an order of magnitude that moves with the input. This sweep lands nearby. The ratio of amplitude root-mean-squares is $0.970$.

<a id="notes"></a>
## 4. Notes

<a id="note-1"></a>
### 4.1 Performance and arithmetic

A three-band split does not have the clean original construction of the two-band QMF. The WebRTC design feels like an extension outward from that QMF, and that extension cannot meet the perfect-reconstruction condition of three bands. The design also does not seem to treat reconstruction error as a requirement. Looking at the code, the result was not going to be pretty, and the measurement agrees: the error is fairly large.

Many multi-band reconstruction methods now keep the aliasing down and the magnitude flatter. A variant of those could be used to improve this three-band split.

The upsampling and downsampling trick is genuinely clever, and it is also tightly constrained. The filter length has to satisfy the period, which directly constrains the filter design. The quality of a subband split is decided by that design.

The arithmetic, against an ordinary three-phase bank, is below. The same length-48 prototype, one frame, one channel. $N$ products that are then added count as $N$ multiplies and $N-1$ adds.

| | Ordinary three-phase multiplies | Ordinary three-phase adds | This implementation, multiplies | This implementation, adds |
|--|--|--|--|--|
| Analysis, per band-rate sample | 144 | 141 | 70 | 57 |
| Analysis, per frame | 23040 | 22560 | 11200 | 9120 |
| Synthesis, per frame | 23040 | 22560 | 12800 | 9120 |
| Total, per frame per channel | 46080 | 45120 | 24000 | 18240 |

The multiplies are about half of the ordinary three-phase count, and the adds are about four tenths. The saving comes from sharing the short FIR across the three bands.

<a id="note-2"></a>
### 4.2 Aliasing fold of the three-phase downsample

One question comes up when a subband method is first learned. Take this 48 kHz three-band split. Downsampling to 16 kHz, how can the third band, 16–24 kHz, survive?

Under the nominal passbands ($H_0$ keeps 0–8 kHz, $H_1$ keeps 8–16 kHz, $H_2$ keeps 16–24 kHz), downsampling after the filter is, approximately, sampling that band's continuous spectrum at 16 kHz. That is a convolution of the spectrum with an impulse train spaced 16 kHz apart, a periodic copy at $\pm 16\\,\mathrm{kHz}$. The new sampling can resolve the shaded interval $\pm 8\\,\mathrm{kHz}$:

![Periodic copies of the three band spectra when sampled at 16 kHz](images/band3_fig_replicas.png)

Titles and axis labels in the figure are Chinese. The title is 以 16 kHz 采样：频谱按 $\pm 16\\,\mathrm{kHz}$ 周期复制, sampling at 16 kHz, the spectrum copied every $\pm 16\\,\mathrm{kHz}$. Three panels: 低带 (low band), original lobes on $-8\ldots 0$ and $0\ldots 8$; 中带 (middle band), original lobes on $-16\ldots-8$ and $8\ldots 16$; 高带 (high band), original lobes on $-24\ldots-16$ and $16\ldots 24$. Each panel has three rows: 平移 $+16\\,\mathrm{kHz}$ (shift by $+16\\,\mathrm{kHz}$), 原始 (original), and 平移 $-16\\,\mathrm{kHz}$ (shift by $-16\\,\mathrm{kHz}$). Blue is 正频率 (positive frequency), orange is 负频率 (negative frequency; the conjugate of a real signal), and the shaded band is 子带可区分范围 $\pm 8\\,\mathrm{kHz}$ (the $\pm 8\\,\mathrm{kHz}$ the subband can tell apart). The horizontal axis is 频率 / kHz.

- **Low band $b=0$.** The original lobes are already on $-8\ldots 0$ and $0\ldots 8$. Inside $\pm 8\\,\mathrm{kHz}$ there is only the original lobe. 0–8 kHz is still the original positive frequency, and the direction is unchanged.
- **Middle band $b=1$ (8–16 kHz folds into 0–8 kHz).** The original lobes are on $-16\ldots-8$ and $8\ldots 16$. The negative-frequency lobe, shifted by $+16\\,\mathrm{kHz}$, enters $0\ldots 8$. The positive-frequency lobe, shifted by $-16\\,\mathrm{kHz}$, enters $-8\ldots 0$. Inside the subband the direction is reversed: $f$ lands on $16-f$ (a full-band 12 kHz lands on a subband 4 kHz).
- **High band $b=2$ (16–24 kHz folds into 0–8 kHz).** The original lobes are on $-24\ldots-16$ and $16\ldots 24$. The positive-frequency lobe, shifted by $-16\\,\mathrm{kHz}$, enters $0\ldots 8$ ($16\to 0$, $24\to 8$). The negative-frequency lobe, shifted by $+16\\,\mathrm{kHz}$, enters $-8\ldots 0$. The direction is unchanged.

So the second and third subbands seen on 0–8 kHz are aliased, folded copies. If the filters were ideal, there would be no aliasing at that point. No such ideal filter exists, so the aliasing has to be held down by some other means.

There is a useful way to see this. Signal processing is an application of information theory, and the precision of the information matters much more than its position. Treat each frequency bin as a place, and at each place put water of a certain color and a certain height. Scramble the places. When can the original arrangement be restored, and when can it not? That depends on how the scramble was done. Position can be recorded in many ways. When the color and the height of the water differ, swapping cups does not matter, and the restoration still works. Once the water from different cups is mixed, restoration is hard. Under ideal filters, the operation here is a swap of positions. The WebRTC 3A algorithms that follow are almost all per-bin. After analysis and synthesis put each bin back, the processing of the second and third bands comes back with them.
