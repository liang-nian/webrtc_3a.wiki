# Two-Band QMF

[中文](QMF) · [Home](Home)

Previous: [WebRTC 3A](WebRTC-Audio-Pipeline) · Next: [Three-Band Split](Three-Band)

## Contents

- [1. Signal model](#model)
  - [1.1 Perfect reconstruction for analysis and synthesis](#pr)
  - [1.2 The QMF derivation and the WebRTC two-band implementation](#qmf)
- [2. Worked example](#example)
- [3. Simulation](#simulation)
  - [3.1 Code and the formulas it implements](#simulation-api)
  - [3.2 Simulation setup](#simulation-design)
  - [3.3 Simulation results](#simulation-results)
- [4. Notes](#notes)

Following the [WebRTC 3A](WebRTC-Audio-Pipeline) audio path in the previous section, the first node with a special treatment is subband analysis and synthesis. The WebRTC 3A core runs at 16 kHz, but the input may be 32 kHz or 48 kHz, so the signal is split into two bands or three bands according to the sample rate. This section is the two-band method. The three-band split at 48 kHz is on the [three-band](Three-Band) page.

A subband split comes up often in production, and the usual case is two bands. A two-band split is usually built as a QMF filter bank so that it can be perfectly reconstructed. The two-band split in WebRTC 3A is this design.

The derivations below follow my own simplified reading. They may not be fully rigorous.

**Symbols used throughout**

![Symbol table](images/qmf_fig_symbols.png)

The figure is a table. The columns are 符号 (symbol) and 含义 (meaning). In order, the rows are: $n,m$, full-band / subband time index; $k$, convolution tap, also the FIR tap index; $\ell$, alias order and the index of the sum over roots of unity; $b$, band index; $f_s$, full-band sample rate; $x(n)$, $X(z)$, the full-band input and its $z$ transform; $\hat x(n)$, $\hat X(z)$, the full-band output after the synthesis bands are summed; $M$, the number of bands and the downsampling / upsampling factor; $h_b(n)$, $H_b(z)$, the analysis filter of band $b$; $f_b(n)$, $F_b(z)$, the synthesis filter of band $b$, often already including the gain $M$; $u_b(n)$, $U_b(z)$, the full-band signal after analysis and before downsampling; $y_b(m)$, $Y_b(z)$, band $b$ after downsampling, at sample rate $f_s/M$; $s_b(m)$, $S_b(z)$, the subband signal after processing, equal to $y_b$ on an idle run; $\tilde s_b(n)$, $\tilde S_b(z)$, the full-band signal after inserting $M-1$ zeros; $\hat u_b(n)$, band $b$ after synthesis filtering and before the sum; $W=e^{-j 2\pi/M}$, a primitive $M$-th root of unity; $\iota(n)$, the decimation gate; $\Sigma(n)$, the geometric sum in that gate; $\gamma=W^{-n}$, its common ratio; $T(z)$, the distortion function; $A_\ell(z)$, the aliasing function of order $\ell$, written $A_1(z)$ when $M=2$; $c$, the PR gain in $T(z)=c z^{-n_d}$; $n_d$, the pure PR delay in samples; $a$, $a^{(i)}$, a first-order allpass coefficient, or the cascade of chain $i$; $G(z)$, $G_i(z)$, the allpass, not the alias term $A_\ell$; $\Pi(z)$, $Q(z)$, the parallel branches $\Pi=G_1(z^2)$ and $Q=z^{-1}G_2(z^2)$; $E(z)$, $O(z)$, the even and odd subsequences at half rate; $V_1$, $V_2$, $G_1 O$ and $G_2 E$ at half rate; $\sigma_+(z)$, $\sigma_-(z)$, the low/high sum and difference on the synthesis side; $z$, the $z$-transform variable; $\omega$, normalized angular frequency in rad/sample.

<a id="model"></a>
## 1. Signal model

<a id="pr"></a>
### 1.1 Perfect reconstruction for analysis and synthesis

One analysis/synthesis pass can be written: input → analysis filtering → downsample by $M$ → (subband processing) → upsample by $M$ → synthesis filtering → output. The input is the full-band signal $x(n)$. The analysis bank is $M$ filters in parallel, and the same input enters every branch,

$$
u_b(n)=\sum_{k} h_b(k)\\,x(n-k),\qquad b=0,\ldots,M-1.
$$

In the $z$ domain

$$
U_b(z)=H_b(z)\\,X(z).
$$

The passband of $H_b$ decides which slice of the spectrum band $b$ mostly keeps. At this point the sample rate of $u_b$ has not changed. Downsample by $M$:

$$
y_b(m)=u_b(Mm).
$$

Write "keep 1 sample out of every $M$" as a gate built from $M$ roots of unity. Set

$$
\iota(n)=\frac{1}{M}\sum_{\ell=0}^{M-1} W^{-\ell n}.
$$

The sum

$$
\Sigma(n)=\sum_{\ell=0}^{M-1}\big(W^{-n}\big)^{\ell}.
$$

is a geometric series with common ratio $\gamma=W^{-n}$. Two cases:

- **$n=Mm$ (a sample that is kept).** $W^{-n}=(W^{M})^{-m}=1$, so every term is 1, $\Sigma(n)=M$, and therefore $\iota(n)=1$.
- **$n\not\equiv 0\pmod{M}$ (a sample that is dropped).** $\gamma=W^{-n}\neq 1$ (the order of $W$ is exactly $M$, so $\gamma=1$ only when $M\mid n$). The geometric-sum formula gives

$$
\Sigma(n)=\frac{1-\gamma^{M}}{1-\gamma}.
$$

In the numerator $\gamma^{M}=W^{-nM}=(W^{M})^{-n}=1$, so $1-\gamma^{M}=0$, while the denominator $1-\gamma\neq 0$. Thus $\Sigma(n)=0$ and $\iota(n)=0$.

So this is in fact the decimation function

$$
\iota(n)=
\begin{cases}
1, & n=Mm,\\\\
0, & \text{every other } n.
\end{cases}
$$

The sequence that is kept is $u_b(n)\\,\iota(n)$. After the kept samples are taken, downsampling throws away the zeros and the sum runs only on $n=Mm$:

$$
\begin{aligned}
Y_b(z)
&=\sum_{m}u_b(Mm)\\,z^{-m}
=\sum_{n}u_b(n)\\,\iota(n)\\,(z^{1/M})^{-n}\\\\
&=\frac{1}{M}\sum_{\ell=0}^{M-1}\sum_{n}u_b(n)\\,(z^{1/M}W^{\ell})^{-n}
=\frac{1}{M}\sum_{\ell=0}^{M-1}U_b\big(z^{1/M}W^{\ell}\big).
\end{aligned}
$$

Substitute $U_b=H_b X$:

$$
Y_b(z)
=\frac{1}{M}\sum_{\ell=0}^{M-1}
H_b\big(z^{1/M}W^{\ell}\big)\\,
X\big(z^{1/M}W^{\ell}\big).
$$

On $z=e^{j\omega}$, $W^{\ell}$ shifts the full-band frequency by $\ell\cdot f_s/M$. The $z$-domain derivation looks heavy, but it is the aliasing that downsampling produces. Aliasing in frequency can be read as resampling a continuous signal that has just been reconstructed. A sampled sequence is, in essence, a train of impulses in frequency, so the convolution is taken in steps of the multi-band downsampling interval, mapped onto the $z$ plane, and the filtered slice is shifted and rebuilt. Some of the subbands land at low frequency exactly by this aliasing. Analysis and synthesis are therefore exposed to aliasing, and how bad it is depends on the filter-bank design.

Only analysis plus synthesis is under test here, so whether $x$ can be recovered is the question. Set

$$
s_b(m)=y_b(m),\qquad S_b(z)=Y_b(z).
$$

Each band inserts $M-1$ zeros between adjacent samples, stretching time by $M$. A factor $z^{-m}$ in $S_b(z)$ becomes $z^{-Mm}$, and the variable is replaced by $z^M$:

$$
\tilde S_b(z)=S_b(z^M).
$$

Using $S_b=Y_b$ and the downsampling formula,

$$
\begin{aligned}
\tilde S_b(z)
&=Y_b(z^M)
=\frac{1}{M}\sum_{\ell=0}^{M-1}
H_b(z W^{\ell})\\,X(z W^{\ell}).
\end{aligned}
$$

The inserted zeros spread the $M$ stacked spectra back across the full band, so each upsampled branch contains $X(z)$, $X(zW)$, …, $X(zW^{M-1})$ at once.

After upsampling, each of the $M$ branches passes through one synthesis filter, and the branches are summed:

$$
\begin{aligned}
\hat u_b(n)&=\sum_{k} f_b(k)\\,\tilde s_b(n-k),\\\\
\hat x(n)&=\sum_{b=0}^{M-1}\hat u_b(n).
\end{aligned}
$$

In the $z$ domain

$$
\hat X(z)=\sum_{b=0}^{M-1}F_b(z)\\,\tilde S_b(z).
$$

Substitute $\tilde S_b$ and exchange the order of summation:

$$
\begin{aligned}
\hat X(z)
&=\sum_{b=0}^{M-1}F_b(z)\cdot\frac{1}{M}\sum_{\ell=0}^{M-1}
H_b(z W^{\ell})\\,X(z W^{\ell})\\\\
&=\frac{1}{M}\sum_{\ell=0}^{M-1}X(z W^{\ell})
\sum_{b=0}^{M-1}F_b(z)\\,H_b(z W^{\ell}).
\end{aligned}
$$

This is the analysis/synthesis relation of an $M$-band filter bank. The output is a linear combination of $M$ shifted copies of the input, and each shift carries the weight $\sum_b F_b(z)H_b(zW^{\ell})$.

Separate $\ell=0$ from $\ell=1,\ldots,M-1$. Define

$$
\begin{aligned}
T(z)
&=\frac{1}{M}\sum_{b=0}^{M-1}F_b(z)\\,H_b(z),\\\\[4pt]
A_{\ell}(z)
&=\frac{1}{M}\sum_{b=0}^{M-1}F_b(z)\\,H_b(z W^{\ell}),
\qquad \ell=1,\ldots,M-1.
\end{aligned}
$$

Then

$$
\hat X(z)=T(z)\\,X(z)+\sum_{\ell=1}^{M-1}A_{\ell}(z)\\,X(z W^{\ell}).
$$

- $T(z)$ is the **distortion function**. It multiplies the unshifted $X(z)$. If $T(z)=c\\,z^{-n_d}$ with $c\neq 0$, the output is only a gain and a delay on the input. That is **perfect reconstruction (PR)**. Requiring only that $|T(e^{j\omega})|$ be approximately constant is **approximate magnitude reconstruction**; the phase may still be nonlinear. In speech, if a perfect auditory reconstruction is not the goal, the phase requirement is not that strict. What matters is that the magnitude stay flat.
- $A_{\ell}(z)$ is the **aliasing function of order $\ell$**, the formula for the aliasing that upsampling and downsampling produce. In frequency, $X(zW^{\ell})$ is a copy of the spectrum shifted by $\ell\cdot f_s/M$. When the coefficient is not zero, aliased energy leaks back into the output. The number of alias terms is tied to the number of bands, but each term, on the continuous line, has infinitely many shifts.

For the aliasing to vanish, the strict condition is

$$
A_{\ell}(z)=0,\qquad \ell=1,\ldots,M-1
$$

After the aliasing is gone, $\hat X(z)=T(z)X(z)$. Setting $T(z)=c\\,z^{-n_d}$ is then PR. In practice it is almost impossible to make every term exactly zero, so many constructions try to drive the sum as close to zero as they can, which means the terms cancel one another through their phase.

<a id="qmf"></a>
### 1.2 The QMF derivation and the WebRTC two-band implementation

Two bands are the $M=2$ case of §1.1. With $M=2$, $W=e^{-j\pi}=-1$, so only one alias term remains:

$$
\begin{aligned}
T(z)
&=\frac{1}{2}\Big(F_0(z)\\,H_0(z)+F_1(z)\\,H_1(z)\Big),\\\\[4pt]
A_1(z)
&=\frac{1}{2}\Big(F_0(z)\\,H_0(-z)+F_1(z)\\,H_1(-z)\Big),\\\\[4pt]
\hat X(z)
&=T(z)\\,X(z)+A_1(z)\\,X(-z).
\end{aligned}
$$

Alias cancellation requires $A_1(z)=0$, that is

$$
F_0(z)\\,H_0(-z)+F_1(z)\\,H_1(-z)=0.
$$

Perfect reconstruction also requires $T(z)=c\\,z^{-n_d}$ with $c\neq 0$. In frequency that is $T(e^{j\omega})=c\\,e^{-j\omega n_d}$: constant magnitude, and phase linear in $\omega$ (linear phase). A flat $|T|$ alone is approximate magnitude reconstruction; the phase may still be nonlinear.

From this there is a classical perfect-reconstruction solution, the QMF filter bank

$$
H_1(z)=-H_0(-z),\qquad
F_0(z)=2H_0(z),\qquad
F_1(z)=-2H_1(z).
$$

Substituted back, the aliasing is identically zero. WebRTC builds this bank from allpasses. Start from an allpass IIR. Each section recurs as

$$
y(n)=x(n-1)+a\big(x(n)-y(n-1)\big),\qquad |a|<1.
$$

Rearrange:

$$
y(n)+a\\,y(n-1)=a\\,x(n)+x(n-1).
$$

The $z$ transform from rest is

$$
Y(z)\big(1+a z^{-1}\big)=X(z)\big(a+z^{-1}\big)
\quad\Rightarrow\quad
G(z)=\frac{a+z^{-1}}{1+a\\,z^{-1}}.
$$

On the unit circle $|a+e^{-j\omega}|^2=|1+a e^{-j\omega}|^2=1+2a\cos\omega+a^2$, so $|G(e^{j\omega})|=1$. Also $G(1)=1$. The section changes only phase, not magnitude, and one coefficient is enough to write the filter.

How an allpass becomes a lowpass and a highpass is not derived here. See Vaidyanathan, *Multirate Systems and Filter Banks*, the parallel allpass power-complementary structure; and Regalia, Mitra, and Vaidyanathan, "The digital all-pass filter: A versatile signal processing building block," Proc. IEEE, 1988. Only the conclusion is used below. Construct

$$
\begin{aligned}
\Pi(z)&=G_1(z^2),\\\\
Q(z)&=z^{-1}G_2(z^2),\\\\
H_0(z)&=\frac{1}{2}\big(\Pi(z)+Q(z)\big)
=\frac{1}{2}\Big(G_1(z^2)+z^{-1}G_2(z^2)\Big),\\\\
H_1(z)&=\frac{1}{2}\big(\Pi(z)-Q(z)\big)
=\frac{1}{2}\Big(G_1(z^2)-z^{-1}G_2(z^2)\Big).
\end{aligned}
$$

On the unit circle $z=e^{j\omega}$, $|G_1(e^{j2\omega})|=|G_2(e^{j2\omega})|=1$ and $|e^{-j\omega}|=1$, so $|\Pi|=|Q|=1$. Then

$$
\begin{aligned}
\big|H_0(e^{j\omega})\big|^2+\big|H_1(e^{j\omega})\big|^2
&=\frac{1}{4}\Big(|\Pi+Q|^2+|\Pi-Q|^2\Big)
=\frac{1}{4}\big(2|\Pi|^2+2|Q|^2\big)
=1.
\end{aligned}
$$

The bank is power complementary. A first-order section $G(z)=(a+z^{-1})/(1+a z^{-1})$ satisfies $G(1)=1$, and after the cascade $G_1(1)=G_2(1)=1$.

- At DC, $z=1$ (frequency 0): $\Pi(1)=G_1(1)=1$, $Q(1)=1\cdot G_2(1)=1$, so
  $$
  H_0(1)=\frac{1}{2}(1+1)=1,\qquad
  H_1(1)=\frac{1}{2}(1-1)=0.
  $$
- At Nyquist, $z=-1$: $\Pi(-1)=G_1((-1)^2)=G_1(1)=1$, $Q(-1)=(-1)G_2(1)=-1$, so
  $$
  H_0(-1)=\frac{1}{2}(1-1)=0,\qquad
  H_1(-1)=\frac{1}{2}\big(1-(-1)\big)=1.
  $$

So $H_0$ passes DC and stops Nyquist, and $H_1$ does the opposite. They are the lowpass and the highpass, and the highpass/lowpass pair that was required is in hand. This is only a blunt check. For the derivation in the forward direction, the references above are the place to go.

The prototype of a two-band split is: lowpass and highpass, then downsample, and the two bands appear. WebRTC starts from that picture and, by the filter design and a few algorithmic tricks, spends less memory and less arithmetic.

Split the input into even and odd sequences. Filter with the lowpass $H_0 X$ designed above:

$$
\begin{aligned}
H_0(z)\\,X(z)
&=\frac{1}{2}\Big(G_1(z^2)+z^{-1}G_2(z^2)\Big)
\Big(E(z^2)+z^{-1}O(z^2)\Big)\\\\
&=\frac{1}{2}\Big[
G_1(z^2)\\,E(z^2)
+z^{-1}G_1(z^2)\\,O(z^2)
+z^{-1}G_2(z^2)\\,E(z^2)
+z^{-2}G_2(z^2)\\,O(z^2)
\Big].
\end{aligned}
$$

Separate even powers from odd powers (even time from odd time):

- Even time (no lone $z^{-1}$):
  $\displaystyle
  \frac{1}{2}\Big(G_1(z^2)\\,E(z^2)+z^{-2}G_2(z^2)\\,O(z^2)\Big)$.
- Odd time (exactly one $z^{-1}$):
  $\displaystyle
  \frac{z^{-1}}{2}\Big(G_1(z^2)\\,O(z^2)+G_2(z^2)\\,E(z^2)\Big)$.

Then downsample, keeping the odd instants $n=2m+1$ of the analysis output:

$$
Y_0(z)=\frac{1}{2}\big(G_1(z)\\,O(z)+G_2(z)\\,E(z)\big).
$$

The WebRTC implementation first computes $V_1=G_1 O$ and $V_2=G_2 E$, then $Y_0=\frac12(V_1+V_2)$. Expand $H_1 X$ the same way for the $H_1$ already defined. The coefficient at odd time is

$$
\frac{z^{-1}}{2}\Big(G_1(z^2)\\,O(z^2)-G_2(z^2)\\,E(z^2)\Big),
$$

and after downsampling

$$
Y_1(z)=\frac{1}{2}\big(G_1(z)\\,O(z)-G_2(z)\\,E(z)\big)
=\frac{1}{2}(V_1-V_2).
$$

The matching synthesis uses the same shape as in the first part, $F_0=2H_0$ and $F_1=-2H_1$:

$$
\begin{aligned}
F_0(z)&=G_1(z^2)+z^{-1}G_2(z^2),\\\\[4pt]
F_1(z)&=-G_1(z^2)+z^{-1}G_2(z^2).
\end{aligned}
$$

No processing is applied in the subbands: $S_b=Y_b$. After upsampling the two branches are $Y_0(z^2)$ and $Y_1(z^2)$, and the synthesis output is

$$
\hat X(z)=F_0(z)\\,Y_0(z^2)+F_1(z)\\,Y_1(z^2).
$$

Substitute $F_0$ and $F_1$ and collect $G_1(z^2)$ and $z^{-1}G_2(z^2)$:

$$
\begin{aligned}
\hat X(z)
&=G_1(z^2)\big(Y_0(z^2)-Y_1(z^2)\big)
+z^{-1}G_2(z^2)\big(Y_0(z^2)+Y_1(z^2)\big).
\end{aligned}
$$

Analysis already has $Y_0=\frac12(V_1+V_2)$ and $Y_1=\frac12(V_1-V_2)$, so the half-rate sum and difference cancel the $\frac12$:

$$
\begin{aligned}
\sigma_+(z)&=Y_0(z)+Y_1(z)=V_1(z)=G_1(z)\\,O(z),\\\\
\sigma_-(z)&=Y_0(z)-Y_1(z)=V_2(z)=G_2(z)\\,E(z).
\end{aligned}
$$

Therefore

$$
\hat X(z)=G_1(z^2)\\,\sigma_-(z^2)+z^{-1}G_2(z^2)\\,\sigma_+(z^2).
$$

The first term contains only even powers of $z$, which is even time. The second term carries a single $z^{-1}$, which is odd time. In the implementation: form $\sigma_+$ and $\sigma_-$ from the low and high bands, then **swap** the two allpass chains — $\sigma_+$ through $G_2$ is written to the odd samples, $\sigma_-$ through $G_1$ is written to the even samples — which matches the expression above. This is the sum-and-difference algorithm WebRTC uses. It is a two-band QMF, simplified by the special structure of these filters.

The analysis/synthesis bank $\\{H_0,H_1,F_0,F_1\\}$ is now fixed. Distortion and aliasing of the two-band split are

$$
\begin{aligned}
T(z)
&=\frac{1}{2}\Big(F_0(z)\\,H_0(z)+F_1(z)\\,H_1(z)\Big),\\\\[4pt]
A_1(z)
&=\frac{1}{2}\Big(F_0(z)\\,H_0(-z)+F_1(z)\\,H_1(-z)\Big).
\end{aligned}
$$

Substitute the first part: $A_1(z)=0$, and

$$
T(z)=H_0(z)^2-H_1(z)^2=z^{-1}G_1(z^2)G_2(z^2),
$$

so $|T(e^{j\omega})|=1$ ($T$ is an allpass, not a pure delay of finite order).

WebRTC uses a cascade of 3 allpass sections. The current `splitting_filter.c` stores the coefficients as `float` and computes in floating point. The numbers come from the Q16 fixed-point table in an older copy of the same file (`uint16`, with 1.0 corresponding to $2^{16}=65536$):

$$
a^{(1)}_{\mathrm{Q16}}=(6418,\ 36982,\ 57261),\qquad
a^{(2)}_{\mathrm{Q16}}=(21333,\ 49062,\ 63010).
$$

Fixed point to float is division by $2^{16}$. In the old implementation the coefficients were Q16 and the samples were Q10; a product followed by a right shift of 16 is multiplication by $a_{\mathrm{Q16}}/65536$:

$$
a=\frac{a_{\mathrm{Q16}}}{65536}.
$$

Rounded into `float32`, the values match the floating-point literals in the source bit for bit:

$$
\begin{aligned}
a^{(1)} &= (0.0979309082,\ 0.5643005371,\ 0.8737335205)
&&\text{(branch $G_1$)},\\\\
a^{(2)} &= (0.3255157471,\ 0.7486267090,\ 0.9614562988)
&&\text{(branch $G_2$)}.
\end{aligned}
$$

With these coefficients, at $f_s=32\\,\mathrm{kHz}$, the plots of $|H_b|$, $|F_b|$, $|T|$, and $|A_1|$ show a split near 8 kHz at about $-3.01\\,\mathrm{dB}$. In the passband $|F_b|=2|H_b|$. At DC, $H_0\approx 1$ and $H_1\approx 0$; at Nyquist it is the other way around. $|T|$ sits on 0 dB, and $|A_1|$ is about $10^{-13}$.

![Analysis filters and synthesis filters](images/qmf_fig_filters.png)

Titles and axis labels in the figure are Chinese. The upper panel, 分析滤波器, is the analysis filters: blue $|H_0|$ is the lowpass, orange $|H_1|$ is the highpass, and they cross near 8 kHz. The lower panel, 综合滤波器, is the synthesis filters. The passband sits about 6 dB higher, which is $|F_b|=2|H_b|$. The horizontal axis is 频率 / kHz, frequency in kHz, and the vertical axis is 幅度 / dB, magnitude in dB.

![Distortion and aliasing](images/qmf_fig_TA.png)

The panel is titled 失真 $T$ 与混叠 $A$, distortion $T$ and aliasing $A$. $|T|$ lies on 0 dB from 0 to 16 kHz. $|A|$ is down at the floor of the axis. The theoretical error is very small.

<a id="example"></a>
## 2. Worked example

The hand calculation keeps a single allpass section. The recursion is the same as one section of `WebRtcSpl_AllPassQMF`. WebRTC cascades that section three times, with the coefficients $a^{(1)}$ and $a^{(2)}$ from §1.2. Here

$$
\begin{aligned}
a^{(1)} &= \tfrac12 &&\text{(branch $G_1$, odd samples)},\\\\
a^{(2)} &= \tfrac14 &&\text{(branch $G_2$, even samples)}.
\end{aligned}
$$

All state starts at 0. Four input samples:

$$
x(n): 1,\\;1,\\;1,\\;1 \qquad n=0,1,2,3.
$$

The recursion is $y(n)=x(n-1)+a\big(x(n)-y(n-1)\big)$, and missing history is 0.

**Analysis.** The odd samples $1,1$ enter $G_1$, and the even samples $1,1$ enter $G_2$.

$$
\begin{aligned}
f_1(0)&=0+\tfrac12(1-0)=\tfrac12,\\\\
f_1(1)&=1+\tfrac12\big(1-\tfrac12\big)=\tfrac54,\\\\[4pt]
f_2(0)&=\tfrac14,\\\\
f_2(1)&=1+\tfrac14\big(1-\tfrac14\big)=\tfrac{19}{16}.
\end{aligned}
$$

$$
\begin{aligned}
\mathrm{low}&=\tfrac12(f_1+f_2)=\big(\tfrac38,\\;\tfrac{39}{32}\big),\\\\
\mathrm{high}&=\tfrac12(f_1-f_2)=\big(\tfrac18,\\;\tfrac{1}{32}\big).
\end{aligned}
$$

**Synthesis.** The sum and the difference cancel the $\tfrac12$ from above, and the two chains are swapped:

$$
\begin{aligned}
\mathrm{low}+\mathrm{high}&=f_1=\big(\tfrac12,\\;\tfrac54\big)
&&\text{into $G_2$, written to the odd samples},\\\\
\mathrm{low}-\mathrm{high}&=f_2=\big(\tfrac14,\\;\tfrac{19}{16}\big)
&&\text{into $G_1$, written to the even samples}.
\end{aligned}
$$

$$
\begin{aligned}
\hat x(0)&=\tfrac12\cdot\tfrac14=\tfrac18,\\\\
\hat x(1)&=\tfrac14\cdot\tfrac12=\tfrac18,\\\\
\hat x(2)&=\tfrac14+\tfrac12\big(\tfrac{19}{16}-\tfrac18\big)=\tfrac{25}{32},\\\\
\hat x(3)&=\tfrac12+\tfrac14\big(\tfrac54-\tfrac18\big)=\tfrac{25}{32}.
\end{aligned}
$$

So

$$
\hat x(n):\ \tfrac18,\\;\tfrac18,\\;\tfrac{25}{32},\\;\tfrac{25}{32}.
$$

These four samples are the output of $T(z)=z^{-1}G_1(z^2)G_2(z^2)$ just after startup, while the allpass memory is still filling.

<a id="simulation"></a>
## 3. Simulation

Repository: https://github.com/liang-nian/webrtc_3a.git (`dev/qmf` branch). The simulation is WebRTC code lifted out of the tree; the WebRTC sources themselves can be read directly.

<a id="simulation-api"></a>
### 3.1 Code and the formulas it implements

`WebRtcSpl_AllPassQMF` chains three first-order allpass sections. The state is six numbers, two per section: the input $x[-1]$ and that section's output $y[-1]$. The coefficient table `WebRtcSpl_kAllPassFilter1` is $G_1$, and `WebRtcSpl_kAllPassFilter2` is $G_2$.

`WebRtcSpl_AnalysisQMF` splits the full band into even and odd samples. `half_in2[i] = in_data[2i]` is the even samples; they go through $G_2$, and the state is `filter_state2`. `half_in1[i] = in_data[2i+1]` is the odd samples; they go through $G_1$, and the state is `filter_state1`. The two outputs are `filter1`, $f_1$, and `filter2`, $f_2$,

$$
\begin{aligned}
\mathrm{low\\_band}&=\tfrac12(f_1+f_2),\\\\
\mathrm{high\\_band}&=\tfrac12(f_1-f_2).
\end{aligned}
$$

What is kept is the filtered odd samples, so

$$
H_0(z)=\tfrac12\big(G_1(z^2)+z^{-1}G_2(z^2)\big),\qquad
H_1(z)=\tfrac12\big(G_1(z^2)-z^{-1}G_2(z^2)\big).
$$

`WebRtcSpl_SynthesisQMF` forms the sum and the difference first. `half_in1 = low + high` goes through $G_2$ and is written at odd time. `half_in2 = low - high` goes through $G_1$ and is written at even time. The two coefficient tables and the state are swapped relative to analysis. Before the samples are clipped to $[-32768, 32767]$, the sequence that is written is

$$
F_0(z)=G_1(z^2)+z^{-1}G_2(z^2)=2H_0(z),\qquad
F_1(z)=-G_1(z^2)+z^{-1}G_2(z^2)=-2H_1(z).
$$

On an idle run, and as long as no sample hits that clip, $T(z)=z^{-1}G_1(z^2)G_2(z^2)$ and $A_1(z)=0$.

<a id="simulation-design"></a>
### 3.2 Simulation setup

The sample rate is $f_s=32\\,\mathrm{kHz}$, the duration is $1\\,\mathrm{s}$, and the amplitude is $0.8$. The frequency rises linearly from $100\\,\mathrm{Hz}$ to $15.5\\,\mathrm{kHz}$. `sim/qmf/qmf_chirp.cc` frames the signal at 10 ms (320 samples), calls `WebRtcSpl_AnalysisQMF`, sends the subbands back unchanged, then calls `WebRtcSpl_SynthesisQMF`. The six-sample state of analysis and of synthesis is kept across frames. The STFT is drawn by `sim/qmf/plot_chirp_stft.py`.

<a id="simulation-results"></a>
### 3.3 Simulation results

The figure is the STFT of the input and of the idle-run output. The color scale is $[-80,0]\\,\mathrm{dB}$. The sweep ridge of the output follows the input. Near the 8 kHz split no second, aliased ridge appears. $|T|$ sits on 0 dB, so the ridge is as strong as the input.

![Linear-sweep input and output STFT](images/qmf_fig_chirp_stft.png)

Titles and axis labels in the figure are Chinese. The title is QMF 空跑：线性扫频输入 / 输出 STFT, an idle QMF run, input and output STFT of a linear sweep, at $f_s=32\\,\mathrm{kHz}$. The upper panel, 输入, is the input. The lower panel, 输出（空跑重建）, is the output of the idle reconstruction. The horizontal axis is 时间 / s, time in seconds, and the vertical axis is 频率 / kHz, frequency in kHz. The color bar is in dB.

The reconstruction is very clean.

<a id="notes"></a>
## 4. Notes

A QMF bank is classical, and it fits the aesthetic of an algorithm: simple, and the pieces agree with each other. There is not much left to say about the bank itself. The filter-bank design and the sum-and-difference algorithm in WebRTC are the interesting part, so they are pulled out here. Underneath it is still an ordinary two-band QMF. What it uses is the special structure of these filters. In WebRTC the 3A core runs at 16 kHz, and the two-band split is applied at a 32 kHz sample rate. Each block is 10 ms, so the largest block is set to 320 samples. At 48 kHz a three-band split is required, and the problem becomes much more involved. That split is on the [three-band](Three-Band) page. Where the 3A sits on the whole path is on the [WebRTC 3A](WebRTC-Audio-Pipeline) page.
