Welcome to the exp2d wiki!

The exponential distribution is a continuous random variable over [0,+&infin;) which maximizes entropy for a set mean. The EXP2D(a,b,c) and EXPND(**a**,**c**) distributions generalize this maximum entropy property over several joint random variables over [0,+&infin;), so it is the maximum entropy distribution for a random variable over the positive real numbers with set marginal means E[X[i]] and also mixed first moments E[X[i]X[j]]. 

![exp2d1](https://user-images.githubusercontent.com/48917933/155464727-6b061137-53f0-45ca-946a-17c55a2583d0.PNG)

![expnd1](https://user-images.githubusercontent.com/48917933/155465215-606f7dfc-9423-4071-bfed-9655db76d44a.PNG)

(Most LaTeX code is generated using https://latexeditor.lagrida.com/)

If we have a d-dimensional distribution, **a** will be d-dimensional, and **c** will be g-dimensional, where g = d*(d-1)/2. **a** corresponds to the
rate or scale parameters that correspond to the mean, and **c** corresponds to the correlation parameters relating to each product of X[i] and X[j]. For
d=2, g=1. The c-terms correspond to the correlation that two variables will have in this space. All a are assumed positive whereas all c's are non-negative, so they can be 0. **c** = **0** corresponds to d uncorrelated exponential distributions.

Here, K is a normalizing constant. For d=2, it is feasible to find it analytically and compute it in Python, WXMaxima, Wolfram Alpha, etc:
![latx_exp2d](https://user-images.githubusercontent.com/48917933/155465862-fd2004ec-506c-4af5-bac4-965ab84202fc.PNG)
![latxexp2d_normalconst1](https://user-images.githubusercontent.com/48917933/155465892-d1165778-aadb-4d85-a183-8df2c063b3d9.PNG)
![latxexp2d_normalconst2](https://user-images.githubusercontent.com/48917933/155465944-f47414da-c70e-481b-a4c6-f5e3a13156f5.PNG)

This can be accessed as follows using the exp2d package:

![pycode1](https://user-images.githubusercontent.com/48917933/155466321-83452337-e6f0-40a4-9d8d-4de73716aebf.PNG)

Here is a plot of the EXP2D distribution with a = 1, b = 1.1, c = .1:

![graphix1](https://user-images.githubusercontent.com/48917933/155466604-69ba3fb7-5905-4844-aceb-ff41bb8ddddb.PNG)

The distribution with c = 0 corresponds to the joint pdf of two independent exponential distributions with scale a and b. This density decays as X,Y
gets further from the origin. Parameters a and b have a symmetric relation, and as such, the marginal distributions of X and Y, the conditional distribution of X|Y and Y|X, and the joint pdf and cdfs can easily be swapped to correspond to the other variable. For example, for the marginals:

![marginalpdfx1](https://user-images.githubusercontent.com/48917933/155467783-555b8957-545b-4e03-b4bc-7e47b2890118.PNG)
![marginalpdfy1](https://user-images.githubusercontent.com/48917933/155468034-1d895a12-525e-4027-ad18-0eaa15cfafad.PNG)

We can plot out the densities of X and Y on python using matplotlib easily:

![marginalsplot1](https://user-images.githubusercontent.com/48917933/155468938-f15f0e9b-96a6-4c70-bff7-bfc26ca8df77.PNG)

One could go on and on, but here's a list of what a package like this should contain (including under construction):
-One file that has the relevant pdf, cdf, ppf and rvs function for X,Y,XY as well as the joint pdf, cdf and rvs
(This one is pretty much done, it just needs to be modified so that the pdf, cdf, etc functions can accept the appropriate vector parameters)
-A wiki detailing the distribution, the derivations and proofs, as well as how to use this an examples of possible results
-One file that contains scripts relevant to statistical inference testing as well as estimation procedures for the parameters (done)
-One file that includes sequential tests (need to rework)
-The general exponential generalization rv (already included)

Here is a seaborn scatterplot matrix for EXPND with a =  [1,1,.97,1.05,1] and c = [.1,.1,0,.1,.2,.1,0,0,.1,.1]: 

![genexp1](https://user-images.githubusercontent.com/48917933/155470906-c733eb2a-c18a-46f2-8e26-e9baf93f7e2f.PNG)











