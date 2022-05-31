• The method of phase-magnitude interpolation (PMI)

• Accurate measure of frequency, magnitude and phase of signal harmonics

• Detection of resonances

The Fast Fourier Transform (FFT) algorithm is an important tool for analyzing and processing signals of various nature.

It allows to reconstruct magnitude and phase spectrum of a signal into the frequency domain by magnitude sample into the time domain, while the method is computationally optimized with modest memory consumption.

Although there is not losing of any information about the signal during the conversion process (calculations are reversible up to rounding), the algorithm has some peculiarities:

1. resolution, a kind of "discrete pixelization" like a histogram
2. the effect of spectral leakage, which causes the characteristic spreading of information along the histogram bars for those signal harmonics whose frequency does not fall very accurately on divisions of the discrete frequency grating

These factors hinder high-precision analysis and fine processing of results further.

![uc?id=12zxd5UkglH5EvqmfOCR4NZUIzGOfhvH9](https://user-content.gitlab-static.net/4b81b0d75b881f10c28a9f2d42bc83dd3737fe77/68747470733a2f2f64726976652e676f6f676c652e636f6d2f75633f69643d31327a786435556b676c48354576716d664f4352344e5a55497a474f6668764839)
 
*Figure 1: the frequency of the C 5 harmonic (516.88 Hz) is close to the one of divisions of the discrete frequency grating, which manifests itself as a clear peak, on the contrary, the frequency of the harmonic G 6 (1594.46 Hz) is between two divisions of the discrete grating, which causes a pronounced effect of spectral leakage*

The article presents an effective way to overcome such "inconvenient" features of the algorithm.

The materials are provided with illustrations, however, for a deeper dive into the topic, it is recommended [to download the Solfeggio desktop application for high-precision signal processing and visualization](http://makeloft.xyz/ru/workroom/solfeggio). With its help, you can examine a signal in details and "probe" its spectrums at various scale levels: from the overall picture up to particular discrete samples.

IMPORTANT! The program and algorithmic developments are free for educational and non-commercial use, but there are a range of important restrictions on usage scopes. Please, before intercalation the presented developments in any projects, carefully read the small [agreement](http://makeloft.xyz/agreement)...

*In the process of creating Solfeggio the patterns had been revealed, which led to the development of phase-magnitude interpolation algorithm for fast Fourier transform (PMI for FFT). At the same time, unsolved problems were formulated.*

Now let's go briefly through the main stages and provisions of the theory of signal processing:

1. a receiver (microphone or other sensor) picks up an analog signal and converts it into equivalent voltage oscillations of electricity

2. an analog-to-digital converter (ADC) with a given frequency (via regular time intervals) measures the voltage level of the input signal and forms an array (frame) of its time discrete samples quantized by the magnitude level

![38ad9f57fb18eae8425e2ab1c9fce782](https://user-content.gitlab-static.net/52ffa4cf79369ff3006e99d685d98257b73a720d/68747470733a2f2f64726976652e676f6f676c652e636f6d2f75633f69643d3146556b434c6534524845695a70465931454f376753396857485147504b594578)

*Figure 2*

3. then, on the basis of the generated frame, the direct FFT is calculated, as a result of which an array of spectral data is obtained at output, it gives some representation of ​​the harmonics of the original analog signal (magnitudes and phases of dominant frequencies), that allows to reconstruct properties of the source analog signal with a certain error (see Fig. 1)

As mentioned earlier, because the spectral representation is discrete and not analog, it has inherent resolution, a kind of histogram-like pixelization, and can also exhibit spectral leakage, which causes a characteristic spreading of information about the harmonics of the signal, the frequency of which does not fall quite accurately at divisions of a discrete frequency grating. In practice, these phenomena complicate the subsequent reconstruction and analysis of the original signals.

It is important to note that the applying of the inverse FFT to the resulting array of spectral data makes it possible to definitely restore the original discrete signal in the time domain (up to rounding), which indicates that there is not information lost from the signal during the conversion. It means that calculations are reversible.

In turn, according to the Nyquist-Shannon-Kotelnikov theorem, an analog signal can be unambiguously and without distortion restored from its discrete time samples, when the sampling frequency is at least twice the frequency of the highest frequency harmonic of the signal. This suggests that by interpolating a discrete signal in the time domain (back to analog) and increase sample rate (re-sampling), higher resolution in the phase-frequency domain can be achieved at the expense of increased computational complexity and memory consumption. This approach is possible, but not always convenient in practice.

RIDDLE №1

*But since it is possible to interpolate a signal in the time domain of representation, maybe there is some kind of interpolation method in the frequency domain? Although there is no mathematical justification for this hypothesis for the moment of this article writing, experimental data indicate that a such approach exists for low-noise signals, and for many common practical situations it gives very accurate and reliable results.*

RIDDLE №2

*Although the accuracy of the method is high, however, some error is inherent in it. Perhaps this error can be reduced by refining the formulas. The question also remains open.*

The interpolation method is intuitive and surprisingly computationally simple. It was experimentally discovered during the development of the Solfeggio tool for high-precision spectral analysis.

So, first, consider the classic Fast Fourier Transform algorithm in C#. Below there are two modifications of the "butterfly" operation (with decimation in time and in frequency), which differ in the order and structure of the cycles, but ultimately lead to the same result

```csharp
		private static void DecimationInFrequency(ref Complex[] sample, System.Func<int, Complex[]> getRotor)
		{
			if (sample.Length < 2) return;
			var length = sample.Length / 2;

			var sampleA = new Complex[length];
			var sampleB = new Complex[length];
			var rotor = getRotor(length);

			for (int i = 0, j = length; i < length; i++, j++)
			{
				var a = sample[i];
				var b = sample[j];

				sampleA[i] = a + b;
				sampleB[i] = (a - b) * rotor[i];
			}

			DecimationInFrequency(ref sampleA, getRotor);
			DecimationInFrequency(ref sampleB, getRotor);

			for (int i = 0, j = 0; i < length; i++) // j += 2
			{
				sample[j++] = sampleA[i];
				sample[j++] = sampleB[i];
			}
		}

```

[gitlab](https://gitlab.com/Makeloft-Studio/Rainbow/-/blob/master/Rainbow/Butterfly.DecimationInFrequency.cs), [bitbucket](https://bitbucket.org/Makeloft/rainbow/src/master/Rainbow/Butterfly.DecimationInFrequency.cs), [github](https://github.com/make-loft/Rainbow/blob/master/Rainbow/Butterfly.DecimationInFrequency.cs)

```csharp
		private static void DecimationInTime(ref Complex[] sample, System.Func<int, Complex[]> getRotor)
		{
			if (sample.Length < 2) return;
			var length = sample.Length / 2;

			var sampleA = new Complex[length];
			var sampleB = new Complex[length];
			var rotor = getRotor(length);

			for (int i = 0, j = 0; i < length; i++) // j+=2
			{
				sampleA[i] = sample[j++];
				sampleB[i] = sample[j++];
			}

			DecimationInTime(ref sampleA, getRotor);
			DecimationInTime(ref sampleB, getRotor);

			for (int i = 0, j = length; i < length; i++, j++)
			{
				var a = sampleA[i];
				var b = sampleB[i] * rotor[i];

				sample[i] = a + b;
				sample[j] = a - b;
			}
		}
```

[gitlab](https://gitlab.com/Makeloft-Studio/Rainbow/-/blob/master/Rainbow/Butterfly.DecimationInTime.cs), [bitbucket](https://bitbucket.org/Makeloft/rainbow/src/master/Rainbow/Butterfly.DecimationInTime.cs), [github](https://github.com/make-loft/Rainbow/blob/master/Rainbow/Butterfly.DecimationInTime.cs)

There are normalization of values after the "butterfly" operation performs and calculation of a rotor

```csharp
	public static partial class Butterfly
	{
		public static Complex[] Transform(this IEnumerable<Complex> sample, bool direct, bool inTime = false)
		{
			var workSample = sample.ToArray();
			var rotors = direct ? DirectRotors : RevertRotors;
			Complex[] getRotor(int length) => rotors.TryGetValue(length, out var rotor)
				? rotor
				: rotors[length] = GenerateRotor(length, direct);

			if (inTime) DecimationInTime(ref workSample, getRotor);
			else DecimationInFrequency(ref workSample, getRotor);

			double normalizationFactor = direct ? workSample.Length / 2 : 2;
			for (var i = 0; i < workSample.Length; i++)
				workSample[i] /= normalizationFactor;

			return workSample;
		}

		static readonly Dictionary<int, Complex[]> DirectRotors = new();
		static readonly Dictionary<int, Complex[]> RevertRotors = new();

		static Complex[] GenerateRotor(int length, bool direct)
		{
			var abs = (Pi.Single / length).InvertSign(direct);
			var rotorBase = new Complex(Cos(abs), Sin(abs));
			var rotor = new Complex[length];
			for (var i = 0; i < length; i++)
				rotor[i] = Complex.Pow(rotorBase, i);
			return rotor;
		}
	}
```

[gitlab](https://gitlab.com/Makeloft-Studio/Rainbow/-/blob/master/Rainbow/Butterfly.cs), [bitbucket](https://bitbucket.org/Makeloft/rainbow/src/master/Rainbow/Butterfly.cs), [github](https://github.com/make-loft/Rainbow/blob/master/Rainbow/Butterfly.PMI.cs)

**The method of phase-magnitude interpolation (PMI)**

Now consider the method of phase-magnitude interpolation (PMI).

![uc?id=12zxd5UkglH5EvqmfOCR4NZUIzGOfhvH9](https://user-content.gitlab-static.net/bacf0721a33d151fb3fa3aaa7c1172156a46b863/68747470733a2f2f64726976652e676f6f676c652e636f6d2f75633f69643d316e68396f79655967494249694c7449346f597271626e573344353754372d6467)

_Figure 3: simplified, the essence of PMI algorithm in search of vertexes with cut peaks at magnitude spectrum combined with characteristic jumps on phase spectrum for further peak reconstruction by certain formulas_

```csharp
public static IEnumerable<Bin> Interpolate(this IList<Bin> spectrum, List<int> resonances = default)
{
	resonances?.Clear();

	var count = spectrum.Count / 2 - 1;
	for (var i = 0; i < count; i++)
	{
		/* Frequency (F); Magnitude (M); Phase (P); */
		spectrum[i + 0].Deconstruct(out var aF, out var aM, out var aP);
		spectrum[i + 1].Deconstruct(out var bF, out var bM, out var bP);
		spectrum[i + 2].Deconstruct(out var cF, out var cM, out var cP);
		spectrum[i + 3].Deconstruct(out var dF, out var dM, out var dP);

		double GetPeakProbabilityByPhase() => Math.Abs(cP - bP) / Pi.Single;
		double GetPeakProbabilityByMagnitude()
		{
			var bcM = (bM + cM) - (aM + dM) / Pi.Half;
			return 
				(aM < bcM && bcM > dM)
				&&
				(bM * 0.95 < bcM && bcM > cM * 0.95)
					? 0.95
					: 0.05;
		}

		var peakProbabilityByPhase = GetPeakProbabilityByPhase();
		var peakProbabilityByMagnitude = GetPeakProbabilityByMagnitude();

		var peakProbability = peakProbabilityByPhase * peakProbabilityByMagnitude;
		if (peakProbabilityByMagnitude > 0.5 && peakProbabilityByPhase < 0.5)
			resonances?.Add(i);

		if (0.5 < peakProbability  && peakProbability < 1.5)
		{
			/*
			var halfStepF = (cF - bF) / 2;
			var bcMiddleF = (bF + cF) / 2;
			var bcOffsetScale = (cM - bM) / (cM + bM);
			var bcF = bcMiddleF + bcOffsetScale * halfStepF;
			*/

			var bcF = (bF * bM + cF * cM) / (bM + cM);
			var bcM = (bM + cM) - (aM + dM) / Pi.Half;
			var bcP = bP + (bcF - bF) * (cP - bP) / (cF - bF);
			/* y(x) = y0 + ( x  - x0) * (y1 - y0) / (x1 - x0) */

			if (cP > bP)
				bcP += Pi.Double * (cF - bcF) / (cF - bF);
			if (bcP > Pi.Single)
				bcP -= Pi.Double;

			var abF = aF + (bcF - bF);
			var abM = aM;
			var abP = aP;

			var dcF = dF + (bcF - cF);
			var dcM = dM;
			var dcP = dP;

			yield return new(in abF, in abM, in abP);
			yield return new(in bcF, in bcM, in bcP);
			yield return new(in dcF, in dcM, in dcP);

			i += 3;
		}
		else
		{
			yield return new(in aF, in aM, in aP);
		}
	}
}
```

[gitlab](https://gitlab.com/Makeloft-Studio/Rainbow/-/blob/master/Rainbow/Filtering.PMI.cs), [bitbucket](https://bitbucket.org/Makeloft/rainbow/src/master/Rainbow/Filtering.PMI.cs), [github](https://github.com/make-loft/Rainbow/blob/master/Rainbow/Filtering.PMI.cs)

**Accurate measure of frequency, magnitude and phase of signal harmonics**

There are following key lines

```csharp
			var bcF = (bF * bM + cF * cM) / (bM + cM);
			var bcM = (bM + cM) - (aM + dM) / Pi.Half;
			var bcP = bP + (bcF - bF) * (cP - bP) / (cF - bF);
			/* y(x) = y0 + ( x  - x0) * (y1 - y0) / (x1 - x0) */

			if (cP > bP)
				bcP += Pi.Double * (cF - bcF) / (cF - bF);
			if (bcP > Pi.Single)
				bcP -= Pi.Double;
```

Exactly by these formulas the frequency, magnitude and phase of a leaked over the spectrum harmonic calculates with fairly high accuracy. The first and third formulas for frequency and phase had been derived intuitively, the second for magnitude had been chosen experimentally. At the time this article writing strictly mathematical justification for these formulas have not found.

Noteworthy that presented formulas work best for a rectangular window, that is, they do not require additional preprocessing of a discrete frame. Using any other window functions only reduces their accuracy. 

The presence of several nearby harmonics in the spectrum can introduce additional distortions into the interpolation accuracy, but for remote from each other harmonics the errors are reduced to a minimum.

From what observations are the formulas have been derived?

Let consider the magnitude and phase spectrums of a single harmonic when the frequency falls on a division of a discrete lattice and on different parts of the interval between two nearby divisions.

The frequency of the _i_-th lattice division can be calculated by the following formula

```csharp
	var binToFrequency = sampleRate / frameSize;
	var binFrequency = i * binToFrequency;
```

![uc?id=12zxd5UkglH5EvqmfOCR4NZUIzGOfhvH9](https://user-content.gitlab-static.net/964c2e39cfb979f27a5f2f93af61c87e9974d2ba/68747470733a2f2f64726976652e676f6f676c652e636f6d2f75633f69643d31564270526e78737653657a76566a564233764d304d375a4d55464b564f41596d)

_Figure 4: the harmonic shift from 516.08 to 566.08 Hz by 10 Hz steps_

When a harmonic hits a grating division, a clear peak is observed in the magnitude spectrum, and the effect of spectral leakage is absent, the magnitude values ​​at the remaining divisions are close to zero. The phase value is also determined with high accuracy, however, sharp phase jumps begin to be observed in the phase spectrum.

With a slight frequency shift into the interval between two grating divisions, the magnitude spectrum begins to show the effect of leakage and a characteristic cutoff of the harmonic's peak, which reaches its maximum in the middle of the interval. In this case, an interesting picture is observed in the phase spectrum: the value of the phase of the harmonic now lies on a straight line that connects the values between two nearby divisions of the lattice, and the rest of the phase spectrum forms smooth curves.

![uc?id=12zxd5UkglH5EvqmfOCR4NZUIzGOfhvH9](https://user-content.gitlab-static.net/d1b2df5d0c0a1c024ee4abbbd48de66b5e2e3885/68747470733a2f2f64726976652e676f6f676c652e636f6d2f75633f69643d315a792d417555763146715f46627977694b6a444252324e686d386556385f4544)

*Figure 5: shift from Figure 4 in more detailed presentation*

Carefully considering of the shift process uncover the following regularity

```csharp
			var halfStepF = (cF - bF) / 2;
			var bcMiddleF = (bF + cF) / 2;
			var bcOffsetScale = (cM - bM) / (cM + bM);
			var bcF = bcMiddleF + bcOffsetScale * halfStepF;
```

Performing substitutions and transformations with simplifications leads to following expressions for calculating the exact harmonic frequency and its phase

```csharp
			var bcF = (bF * bM + cF * cM) / (bM + cM);
					
			var bcP = bP + (bcF - bF) * (cP - bP) / (cF - bF);
			/* y(x) = y0 + ( x  - x0) * (y1 - y0) / (x1 - x0) */

			if (cP > bP)
				bcP += Pi.Double * (cF - bcF) / (cF - bF);
			if (bcP > Pi.Single)
				bcP -= Pi.Double;
```

The magnitude value is a bit more difficult to guess, but with a fairly high accuracy it is described by the expression

```csharp
			var bcM = (bM + cM) - (aM + dM) / Pi.Half;
```

It is necessary to mention methods for detecting leaked peaks in a signal for their further interpolation. There are two characteristic features by which a candidate can be identified: a cut peak in the magnitude spectrum and a jump in the phase spectrum. But the combined probabilistic approach is more reliable.

```csharp
		double GetPeakProbabilityByPhase() => Math.Abs(cP - bP) / Pi.Single;
		double GetPeakProbabilityByMagnitude()
		{
			var bcM = (bM + cM) - (aM + dM) / Pi.Half;
			return 
				(aM < bcM && bcM > dM)
				&&
				(bM * 0.95 < bcM && bcM > cM * 0.95)
					? 0.95
					: 0.05;
		}

		var peakProbabilityByPhase = GetPeakProbabilityByPhase();
		var peakProbabilityByMagnitude = GetPeakProbabilityByMagnitude();

		var peakProbability = peakProbabilityByPhase * peakProbabilityByMagnitude;
		if (peakProbabilityByMagnitude > 0.5 && peakProbabilityByPhase < 0.5)
			resonances?.Add(i);

		if (0.5 < peakProbability && peakProbability < 1.5)
```

**Detection of resonances**

It should be noted that pronounced magnitude cutoffs can also occur at resonances, when two or more significant harmonics lie in the same or nearby intervals of the discrete lattice, but in this case the effect of merging two jumps begins to appear on the phase spectrum, which allows to distinguish resonance from the phenomenon of spectral leakage.

In the general case any two harmonics are resonant, just the characteristic effect of beats begins to become most noticeable when their frequencies are close enough.

![uc?id=12zxd5UkglH5EvqmfOCR4NZUIzGOfhvH9](https://user-content.gitlab-static.net/477469eba0f023b8a6f9c55691cc4ede6478afc6/68747470733a2f2f64726976652e676f6f676c652e636f6d2f75633f69643d31796269655f2d70614f79396436776e39422d314b69623174484a694c6e416158)

*Figure 6: resonant beats*

RIDDLE №3

*An interesting observation: the resonance is very similar to the magnitude modulation of a low-frequency signal by a high-frequency one, for example, the resonance of 440 and 444 hertz is similar to a 4 hertz signal (or frequencies of that order) modulated at about 442 hertz. This assumption requires research, clarification and further verification.*

---

At the final stage, after performing the PMI, it is easy to extract pure harmonic components from the spectral data, which already have not a pixel-by-pixel, but a raster representation (frequency/magnitude/phase).

```csharp
	public static IEnumerable<Bin> EnumeratePeaks(this IList<Bin> spectrum, double silenceThreshold = 0.01)
	{
		var count = spectrum.Count / 2 - 3;
		for (var i = 0; i < count; i++)
		{
			spectrum[i + 0].Deconstruct(out var aF, out var aM, out var aP);
			spectrum[i + 1].Deconstruct(out var bF, out var bM, out var bP);
			spectrum[i + 2].Deconstruct(out var cF, out var cM, out var cP);

			if ((aM + cM) * 0.25d < bM && aM < bM && bM > cM && bM > silenceThreshold)
				yield return spectrum[i + 1];
		}
	}
```

[gitlab](https://gitlab.com/Makeloft-Studio/Rainbow/-/blob/master/Rainbow/Filtering.Basic.cs), [bitbucket](https://bitbucket.org/Makeloft/rainbow/src/master/Rainbow/Filtering.Basic.cs), [github](https://github.com/make-loft/Rainbow/blob/master/Rainbow/Filtering.Basic.cs)

The method allows to identify a set of the most pronounced harmonics of the original signal, after which they can be easily represented as complex numbers or cosine waves for further high-precision processing via basic mathematical operations.

In some cases this provides a value information compression of signals due to the loss of insignificant and noise harmonics, which makes it possible to perform further calculations and transformations more compactly and optimally than working with the original raster arrays. 

RESULTS

The method of phase-magnitude interpolation opens up new possibilities in the field of processing and compression of signals, since it allows to extract with high accuracy its analog-vector information component from a discrete-raster representation of a signal.

---

MIRRORS OF THE ARTICLE

EN: [makeloft](http://makeloft.xyz/lessons/signal-processing/riddles-of-the-fast-fourier-transform), [gitlab](https://gitlab.com/Makeloft-Studio/Rainbow/-/wikis/RIDDLES-OF-THE-FAST-FOURIER-TRANSFORM), [gihub](https://github.com/make-loft/Rainbow/wiki/RIDDLES-OF-THE-FAST-FOURIER-TRANSFORM), [habr](https://habr.com/ru/post/657669/)

RU: [makeloft](http://makeloft.xyz/ru/%D1%83%D1%80%D0%BE%D0%BA%D0%B8/%D0%BE%D0%B1%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B0-%D1%81%D0%B8%D0%B3%D0%BD%D0%B0%D0%BB%D0%BE%D0%B2/%D0%B7%D0%B0%D0%B3%D0%B0%D0%B4%D0%BA%D0%B8-%D0%B1%D1%8B%D1%81%D1%82%D1%80%D0%BE%D0%B3%D0%BE-%D0%BF%D1%80%D0%B5%D0%BE%D0%B1%D1%80%D0%B0%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-%D1%84%D1%83%D1%80%D1%8C%D0%B5), [gitlab](https://gitlab.com/Makeloft-Studio/Rainbow/-/wikis/%D0%97%D0%90%D0%93%D0%90%D0%94%D0%9A%D0%98-%D0%91%D0%AB%D0%A1%D0%A2%D0%A0%D0%9E%D0%93%D0%9E-%D0%9F%D0%A0%D0%95%D0%9E%D0%91%D0%A0%D0%90%D0%97%D0%9E%D0%92%D0%90%D0%9D%D0%98%D0%AF-%D0%A4%D0%A3%D0%A0%D0%AC%D0%95), [gihub](https://github.com/make-loft/Rainbow/wiki/%D0%97%D0%90%D0%93%D0%90%D0%94%D0%9A%D0%98-%D0%91%D0%AB%D0%A1%D0%A2%D0%A0%D0%9E%D0%93%D0%9E-%D0%9F%D0%A0%D0%95%D0%9E%D0%91%D0%A0%D0%90%D0%97%D0%9E%D0%92%D0%90%D0%9D%D0%98%D0%AF-%D0%A4%D0%A3%D0%A0%D0%AC%D0%95), [habr](https://habr.com/ru/post/656133/)

---

PLAYGROUND

[sharplab.io](https://sharplab.io/#v2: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)