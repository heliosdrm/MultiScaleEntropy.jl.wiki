The calculation of multi-scale entropy (MSE) is usually described as an iterative procedure consisting of computing some measure of the entropy of a signal over a range of scales, such that at each scale the fine-grained features of the original signal are smoothed out by some procedure. This allows for a wide range of variants, as reported by [Humeau-Hertier (2015)](http://dx.doi.org/10.3390/e17053110). But many of them can be defined as a particular case of a general procedure, that follows the steps defined below using Recurrence Plots (RP).

Here we consider the following variants:

* The original MSE algorithm as defined by [Costa et al. (2005)](http://dx.doi.org/10.1103/PhysRevE.71.021906).
* The Refined MSE algorithm (RMSE) by [Valencia et al. (2009)](http://dx.doi.org/10.1109/TBME.2009.2021986).
* The Modified MSE algorithm (MMSE) by [Wu et al. (2013)](http://dx.doi.org/10.1016/j.physa.2013.07.075).
* The Composite MSE algorithm (CMSE) by [Wu et al. (2013)](http://dx.doi.org/10.3390/e15031069).
* The Refined Composite MSE algorithm (RCMSE) by [Wu et al. (2014)](http://dx.doi.org/10.1016/j.physleta.2014.03.034).

##1. Filter the original signal

For a given scale *s*, a linear filter of *s*-th order is applied to the original signal, such that the details of smaller temporal scales are smoothed out. This filter is a moving average over *s* points in most MSE variants, except in RMSE, where a low-pass Butterworth filter is applied.

##2. Downsample the filtered signal

Only MMSE works directly on the filtered signal without further transformation. In the original MSE algorithm, the filtered signal is downsampled taking one out of each *s* points; i.e. if the filtered signal is {*f*[1], *f*[2], ...}, the algorithm works on *x*={*f*[*s*], *f*[2*s*], ...} Such sampled points are at the minimum distance from each other to ensure that they convey independent information of the original signal, after having applied the filter of *s*-th order.

However, at large scales this procedure increases the variance of the estimated entropy, and can lead to undefined results. CMSE and its refined variant, RCMSE, work around this problem by taking *s* downsampled series, each taking a different starting point out of all the possible options. The first series is *x*<sub>1</sub>={*f*[*s*], *f*[2*s*], ...}, the second is *x*<sub>2</sub>={*f*[*s*+1], *f*[2*s*+1], ...}, etc.

##3. Define the RP for the downsampled series with target embedding dimensions

The length of the template that is used to compare fragments of the signal with each other is equivalent to the concept of embedding dimension in nonlinear dynamics. Recurrence Plots are built for each of the downsampled time series, after embedding them with the target length *m*, and with *m*+1. The threshold to identify recurrences is set to an arbitrary quantity, which in most algorithms is fixed as a fraction of the standard deviation of the original signal. In the RMSE algorithm, however, the threshold is defined at each scale as a fraction of the standard deviation of the *filtered* signal.

##4. Count the number of recurrences at each point of the time series

Let us use the notation *x*<sub>*k*</sub> to identify the downsampled time series, where *k* accounts for the starting point for downsampling (there may be a unique series, or as many series as the scale size, depending on the option chosen in step §2). For each one of those series there will be two RP, one for the embedding dimension *m*, and another for *m*+1. The *i*-th row or column of those RP accounts for the recurrences of *x*<sub>*k*</sub>(*i*) with the corresponding embedding dimension. All subsequent calculations will depend on the number of such recurrences for each point, which we will call *C*<sub>*k*</sub><sup>*m*</sup>(*i*).

The original MSE algorithm, and all that have been derived from it, are based on the concept of &lsquo;Sample Entropy&rsquo; (SampEn), where self-recurrences are excluded, i.e. the recurrence points in the main diagonal of the RP are not counted. However, it might be possible to define variants based on the concept of &lsquo;Approximate Entropy&rsquo; (ApEn), which is an older estimator of Kolmogorov-Sinai&lsquo;s entropy. In that case, self-recurrences should be included in order to avoid a high risk of undefined results.

##5. Calculate the mean of the recurrences over the time series

The next step is calculating a mean value of *C*<sub>*k*</sub><sup>*m*</sup>(*i*) over all values of *i*, *k*, for each embedding dimension. If there is only one time series, the index *k* is irrelevant and there are two options:

1. Calculate the arithmetic mean over *i*: this is like calculating the overall recurrence rate of the RP, and it is equivalent to using SampEn as estimator of the signal&lsquo;s entropy.

2. Calculate the geometric mean over *i*: equivalent to using ApEn as estimator of the signal&lsquo;s entropy. As noted above, self-recurrences should be included, because otherwise any point without recurrences would yield a null ApEn, and the final result would be undefined.

On the other hand, in the CMSE and RCMSE algorithms there are *s* different time series, so the previous operation will give *s* averages that we will call *R*<sub>*k*</sub><sup>*m*</sup>, for *k*=1,2,...*s*, and they have to be averaged over *k* again. The original definitions of both algorithms are explained in terms of arithmetic means, but CMSE calculates that mean after the next step, whereas RCMSE does it before any other operation. This is equivalent to:

1. Perform an arithmetic mean of *R*<sub>*k*</sub><sup>*m*</sup> over *k* for RCMSE.

2. Perform a geometric mean of *R*<sub>*k*</sub><sup>*m*</sup> over *k* for CMSE.

##6. Calculate the log-ratio between the reccurence means

If the result of the previous step is called *A* for the embedding dimension *m+1*, and *B* for *m*, the final result will be &ndash;log(*A*/*B*) for each scale size. If the size and density of the RP are sufficiently big, *A* should be smaller than *B*, because increasing the embedding dimension implies a reduction of the recurrences. Therefore, the fraction will be smaller than 1, and the negative log will be a positive number, as expected for an entropy measure.

# Summary

These are the steps followed by each alternative:

1. **Original MSE algorithm**: (1) Moving average; (2) One downsampled series; (3) Threshold by a fraction of the std.dev. of the original signal; (4) Exclude self-recurrences; (5) Arithmetic mean of recurrences.

2. **RMSE**: (1) Butterworth filter; (2) One downsampled series; (3) Threshold by a fraction of the std.dev. of the filtered signal; (4) Exclude self-recurrences; (5) Arithmetic mean of recurrences.

3. **MMSE**: (1) Moving average; (2) Full time series; (3) Threshold by a fraction of the std.dev. of the original signal; (4) Exclude self-recurrences; (5) Arithmetic mean of recurrences.

4. **CMSE**: (1) Moving average; (2) Various downsampled series; (3) Threshold by a fraction of the std.dev. of the original signal; (4) Exclude self-recurrences; (5) Geometric mean over the arithmetic means of recurrences.

5. **RCMSE**: (1) Moving average; (2) Various downsampled series; (3) Threshold by a fraction of the std.dev. of the original signal; (4) Exclude self-recurrences; (5) Arithmetic mean over the arithmetic means of recurrences.
