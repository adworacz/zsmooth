# Changelog

## 0.20.2
* Fix DegrainMedian crashing with GREY clips: https://github.com/adworacz/zsmooth/issues/33
* Fix CNR4 weight calculation, which incorrectly weighted large differences and thus caused ghosting: https://github.com/adworacz/zsmooth/issues/34

## 0.20.1
* Fix TemporalRepair mode parameter: https://github.com/adworacz/zsmooth/issues/32

## 0.20.0
* RemoveGrain: Fix bug in parsing of `mode` param. Previously, specifying different modes for planes 1 and 2 were not respected.
* build: Update znver4 builds to disable use of AVX512BF16, per Myrsloik's guidance.
* TemporalSoften: Add `planes` parameter for convenience.
* TemporalSoften: Increase max radius from 7 to 10.

## 0.19.0
* CCD: Add YUV support. This leads to a *massive* speed improvement, when compared to converting a clip to RGB and then
calling CCD on said clip. There are multiple reasons why this is faster, but I'm seeing ~10x speed increase. And that's
not a typo. Just a basic YUV420P8 -> RGB conversion with Lanczos + CCD runs \~36fps (single threaded). Running purely on
the YUV420P8 input nets \~400fps (single-threaded). I was expecting a speed increase, but damn, that's huge.

## 0.18.0
* CCD: ~20% speedup for temporal radius >= 1. The algorithm now operates on prev/next frames simultaneously using
instruction + memory access parallelism.
* Cnr4: Add proper SIMD/vectorized implementation for a 2-3x speedup for temporal radius > 1.

## 0.17.0
* Cnr4: BREAKING CHANGE. Also adjusted the order of arguments, placing the ones most likely to be changed at the front of the function,
and modes less likely to change at the end of the function.
* Cnr4: BREAKING CHANGE. Renamed `*_sense` and `*_str` parameters to new plane array-based `sense` and `str` params. 
* Cnr4: BREAKING CHANGE. Changed the order of `tmode` modes so that they're sorted from strongest to weakest (and fastest to slowest).
* Cnr4: Adjust absolute difference influence so that each channel is handled separately. This prevents large differences
in one plane negatively impacting the denoising results in a different plane.
* Cnr4: Add ref clip support.
* Cnr4: Adjusted Cnr2 mode so that it incorporates all available frames when calculating the current frame. This results
in a more temporally stable output, and honestly is what I should have done originally.
* Cnr4: Add `wmode` parameter support, which allows for incorporating temporal distance into weight calculations. The further 
away a frame is, the less impact it has on the final result. This allows for greater detail retention at the cost of
lesser denoising.
* Cnr4: Added new Cnr2 mode with uses an expanding precalculation radius. The existing Cnr2 mode uses radius 1 (so prev
and next frame) when calculating frames prior to feeding back into calculating the current frame. The new mode uses larger 
radii when it can (so as calculations move closer to the current frame). This results in better denoising and more
detail retention, but it's much more computationally expensive, especially at higher radii.
* CCD: Add ref clip support
* TTempsmooth: Internal refactors and code cleanup. Might be a bit faster, but a whole lot less code.

## 0.16.0
* Add DCTFilter - thanks to Zig, fftw is statically linked on all platforms, so there's no dynamic library dependency
on any OS. And interestingly, it's also *faster* than the original plugin, by ~20% in my tests. Also supports f16
(half float) formats.
* Add Cnr4 - inspired by Cnr2, but with a large number of enhancements in speed, quality, and behavior.

## 0.15.5
* Build wheels with *.avx2 and *.zn4 suffixes to match Vapoursynth r75 behavior. This changes from r74's "v2/v3/v4"
behavior. See https://github.com/vapoursynth/vapoursynth/blob/7c014a375dad60c9f4362e91125257e1a9c8c6ca/src/core/vscore.cpp#L2150-L2153
for refrence.
* Upped VS dependency to r75 in pyproject.toml, for the above reason

## 0.15.4
* Actually force (non-PyPi) builds to target Glibc 2.17 ABI compatibility
* Prevent any non-library files from ending up in PyPi wheels. Windows wheels had extra *.lib files in them previously.

## 0.15.3
* Update CPU architectures based on Myrsloik's "essay": https://github.com/vapoursynth/vapoursynth/issues/1185#issuecomment-4235066569
* This means we now target Haswell instead of the generic `x86_64_v3` target, as well as `Zen 4` albeit with SSE4a
turned off (which was never supported by Intel).

## 0.15.2
* Actually build Python modules with AVX512 turned on for x86_64_v4 targets

## 0.15.1
* Create Python package for Zsmooth, as part of new plugin handling with Vapoursynth r74
* Internal code improvements for IQM, and sorting functions
* Restructured benchmark results to be a bit easier to read

## 0.15
* Fix panic/extra `free` in TTempSmooth. Issue: https://github.com/adworacz/zsmooth/issues/21

## 0.14
* Fix TemporalMedian with planes=0. In short, planes were not being properly copied from the source frame. Fixes #19
* Support optional scenechange handling in TemporalMedian. Closes #16

## 0.13
* Upgrade to Zig 0.15.2 - brings some nice performance improvements for several filters, particularly with AVX512.
* Minor code improvements in VerticalCleaner, Repair, TemporalMedian, TemporalSoften, FluxSmooth, DegrainMedian, and
TTempSmooth. Essentially, I've made updates to use vapoursynth-zig's ZAPI, and compartmentalized the filtering logic,
which shrinks binary size and makes filters easier to test and port (to things like Avisynth or FFMPEG, potentially).
* Fix minor memory leak in Repair - repair clip wasn't freed if an error occurred during plugin init.
* Improve cross-builds - we now take advantage of Zig's build intelligence to
generate build artifacts for all artifacts in parallel.
* Fix several bugs in CCD. 1) we now properly validate the `scale` param based on the clip size, 2) we now use a dynamic
filter diameter/radius for SIMD vector processing, which improves performance when "high" points are not used, and 3) fixed a
corner case bug with the main SIMD vector loop and cases where the radius was >= the SIMD vector size.

## 0.12
* Migrate Median and InterQuartileMean to ZAPI and compartmentalized filter modules to reduce binary
size, improve compatibility, and surprisingly slightly improve performance.
* Fix bug in Median and InterQuartileMean where radii values passed as an array were not respected properly (only the
first value was used.)
* Add SmartMedian - a median thresholded based on variance. Honestly, I really like the results of this one.
* Add TemporalRepair, from RGTools. Consider this experimental, as I have nothing to compare against in the Vapoursynth
world, so the output may be slightly different (buggy) than the Avisynth version. Please file an issue for any
differences found. Note that float formats might be slightly incorrect due to the use of clamping right now - I intend
to remove said clamping in the future.
* Add CCD (CamCorderDenoise), modeled off of a mix of two other implementations (`vs-jetpack` and EndOfEternity's plugin).
Note that the spatial-only output is identical to `vs-jetpack`, but the temporal output (`temporal_radius > 0`) is
*similar* to `vs-jetpack` but not exactly the same. ~~The algorithms should be producing identical output with
`temporal_radius = 3` (other radii are different due to modifications I made to support wider radii than `vs-jetpack`).
I'm honestly not sure why. The approaches should be effectively identical, but I may have misunderstood the Expr-foo that vs-jetpack's version engages in. Or it's all due to rounding
differences, but I think the changes are too great to be the result of just rounding differences. Still, we're 20-30x
faster than `vs-jetpack`.~~ Update: In further testing, it actually looks like my implementation is preserving more
detail, sometimes substantially so, particularly around edges or high contrast areas. There might be a bug in `vs-jetpack`'s version...

## 0.11
* Fix default radius for InterQuartileMean and Median.

## 0.10
* Minor code improvements to FluxSmooth, no change in output/speed.
* Minor code improvements to TemporalMedian, seems like a minor boost in speed.
* Minor code improvements to TemporalSoften, no change in output/speed.
* Enable float "fast-math" for all filters, with a build option for easily switching back to "strict" mode. This brings some performance
  benefits for float formats, at the cost of a potential loss in accuracy. I believe this is an acceptable tradeoff for 
  image processing (this isn't scientific computing). VerticalCleaner seems to be the most positively impacted in terms of
  speed in my benchmarks, but my benchmarks don't use real video so there's little possibility for "subnormals"/"denormals" 
  (aka, floats close to zero but not exactly zero) which can have significant performance impacts without fast math.
* Implement InterQuartileMean radius 2 (5x5 grid).
* Implement InterQuartileMean radius 3 (7x7 grid).
* Significantly speedup InterQuartileMean radius 1 (3x3 grid) with hand written vector version.
* Support disabling processing in InterQuartileMean via `planes` param, or by passing 0 to `radius`.
* Upgrade to Zig 0.14.1
* Implement Median, with support for radius 0-3.

## 0.9
* Add implementation of InterQuartileMean, as made popular by Dogway. Just IQM3 (3x3) support for now, 5x5 will come later.
* Implement TTempSmooth. As per usual, it's faster than the original, anywhere from 2.7x-5x depending on the use case
and the machine running the code.
* Support -1 for `scenechange` parameter in TemporalSoften, which enables reuse of existing scene change 
properties instead of calling SCDetect from Misc filters internally.
* Add `planes` parameter to FluxSmooth, closing a compatibility gap with the original plugin.
Request came from Selur: https://github.com/adworacz/zsmooth/issues/3
* Fix bug in Clense with `next` clip dependencies.
* Upgraded to Zig 0.14.0
* Fix built zips to not include the zig build path in the final zip file any more. This was my mistake and it shouldn't
have happened. All zips should just have the library file now with no directory structure. Sorry about that.
* Fixed build script to work with Zig 0.14.0 and windows builds.
* Changed zip names so that AVX512 (znver4) build is tagged with `znver4` at the end instead of the beginning of the
file name. Should visually sort artifact names better from now on.
* Add AVX512 (znver4) builds for Linux (GNU and Musl).
* Add BENCHMARKS.md to track performance.

## 0.8
* Fix bug pertaining to scene change handling in TemporalSoften. It had a typo in the scene change property names so 
scene change handling was effectively broken.
* Cleaned up / unified build artifact names. The new names for the zips make a lot more sense (to me at least), and
should simplify the lives of package managers. I'm open to feedback / suggestions on a better naming scheme, but this
was the best I could think of on short notice.
* Standardize AVX2 as the default build for x86_64 binaries. 

## 0.7
* Implement Repair (from RemoveGrain). Performance lift is pretty impressive. On my 9950X, I'm seeing ~2-3x performance uplift over the RGVS package, and
10-20x over the RGSF output for many modes. Mode 2-4 and 5 show the most gains. Other modes (like Mode 1) "only" show an
increase of 1.5x over RGVS, but ~2-4x over RGSF. All tests were done single threaded, which provides the most consistent benchmarks.
* Add Linux binary buids for GNU (Glibc) and Musl, in both x86_64 and aarch64 variants. Similar to the
[vs-plugin-build](https://github.com/Stefan-Olt/vs-plugin-build) project, I'm targeting a very old (and thus very
compatible) version of glibc, 2.17 (released in 2012). This should ensure maximum compatibility with various
distributions. There's no significant speed penalty here, as this plugin makes *very* little use of libc functions. We
only allocate memory once for each filter instance to share filter data between the create->getFrame phase.
* Refactor RemoveGrain to simplify code using my Grid helper, which leads to some surprisingly large performance improvements.
Most RG modes are now ~4x faster than RGVS, and ~10-20x faster than RGSF. There are some exceptions, in particular modes 13-16. 
Those modes, which deal with interlaced content and thus "skip lines" (and thus wreak havoc on branch predictors) are
either as fast or slower than RGVS. It's possible that an upgrade to newer versions of Zig (and thus the LLVM
compiler/optimizer) will improve this, but right now performance is sub-par. However, these modes are rarely (if
ever?) actually used in the wild, so I'm not sweating it right now.
* Updated Repair to process all edge pixels using a "mirror" based algorithm. This is different than other
RemoveGrain/Repair implementations which simply skip (copy) edge pixels. This came out of a direct request from the
community: https://github.com/adworacz/zsmooth/issues/6
* Update RemoveGrain to process all edge pixels using a "mirror" based algorithm, just like Repair.
* Implement VerticalCleaner (from RemoveGrain). As always, a bit of a speed boost over RGVS/RGSF. For Mode 1, 8-bit RGB single-threaded content 
on my 9950X, I'm seeing ~7000fps (Zsmooth) vs ~4100 (RGVS). For 32-bit RGB content, I'm seeing \~680 fps (Zsmooth) vs
\~588 fps (RGSF), so less of a perf boost but still a boost. Mode 2 sees a *significant* speed boost - for 8-bit RGB
content, I'm seeing \~4000fps (Zsmooth) and \~88 fps (RGVS). No that's not a typo. For 32-bit content I'm seeing
\~333 fps (Zsmooth) and \~33 fps (RGSF). So about 10x over RGSF.
* Implement Clense. For 8-bit RGB, single threaded, \~2800 fps (Zsmooth) vs \~243 fps (RGVS). For 32-bit, \~393 fps (Zsmooth) vs \~370
fps (RGSF). So about 10x faster than RGVS, but about the same for RGSF.
* Implement Forward/BackwardClense. For 8-bit RGB, single-threaded, \~2800 fps (Zsmooth) vs \~177 fps (RGVS). For
32-bit, \~400 fps (Zsmooth) vs \~128 fps (RGSF). So ~20x faster than RGVS, and ~3x faster than RGSF.

## 0.6
* Add DegrainMedian implementation.
* Optimize TemporalMedian even more. Latest tests show a bump from 340fps to 413fps in 
  single core tests on my laptop. Essentially I heavily reduced branching calculations by
  moving diameter calculations to comptime. This does blow up the size of the binary by about double,
  from about 850kB to 1.6MB, but oh well.
* Refactored internal common code significantly, and introduced a helper type called Grid for operating on a 3x3
  grid of pixels as either scalars or vectors.
* Added more testing to many of the common functions.
* Add generic builds for Mac OS, on x86_64 and aarch64 architectures.

## 0.5
* Final fixes for stride related issues, as reported in https://github.com/adworacz/zsmooth/issues/1
* Fixes implemented in TemporaMedian, TemporalSoften, and FluxSmooth. RemoveGrain was not effected.

## 0.4
* More fixes for stride handling, this time for high bit depth content. I was missing a divide.
* Change all filters to use slices instead of multi-pointers. Provides proper runtime safety checks in Debug mode.

## 0.3
Fixed:
* Use of stride in all filters. I made some incorrect assumptions about being able to ignore stride,
  as Vapoursynth aligns frame allocations to 32-byte (sometimes 64-byte) boundaries, so video like 720x480p was
  broken with my prior implementation.
* Also fixed SIMD vector width calculations, which was causing my vector-based calculations to be off for certain frame
  sizes (like 720x480).

## 0.2
Major changes:
* Add FluxSmooth support
* Substantially improve the performance of TemporalSoften
* Update TemporalMedian to use compile-time generated sorting networks,
  which also leads to execellent performance for all radii.
* Add `scalep` support to all filters, for optional parameter scaling.
* Implement RG Mode 24 (which I missed in v0.1)
* General code cleanup
* More unit tests
* Refactored the README a bit with tables to improve readability.

## 0.1
Initial release.

1. Implemented TemporalMedian
1. Implemented TemporalSoften
1. Implemented all RemoveGrain modes.
1. Implemented support for 8-16 bit integer, and 16-32 bit float in all plugins.
1. Support RBG, YUV, and GRAY in all plugins.
