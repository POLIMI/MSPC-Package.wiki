### MSPC Package Primal

core feature of MSPC package are following:
1. Peak classification : peak will be classified as stringent or weak peak accordingly by user given threshold
2. Report overlapped peak: find overlapped peak from other replicate and export the analyze result into bed files again, where analysis result could be stringent_confirmed if peak were stringent in step 1, and weak_discarded if peak were weak.

3. Fisher combine probability test: we assumed that some peak regions may be dropped that corrupted by noise, so we need to save them, approach is using Fisher test and report combine evidence of peaks.
4. BH correction test: if user given replicate type are Biological,peak stringency process, and Fisher combine probability test to give ease to save peak more; instead, handling technical replicate could be more strict and some peak probably drop off.

###  MSPC Package extension
1. peak visualization process: visualizing the peak in R could be more appealing and capture user interest. utilizing MSPC package could be increased.
2. develop handy shinyapp (a.k.a, handy web data analysis products), to ease to use by uers, and less depend on R studio. good example for doing this are Galaxy tool (might be big scale and not practical to develop such tool by me), or bed tools. But at least I need to give it try and see what happen. TRY TRY TRY !!!