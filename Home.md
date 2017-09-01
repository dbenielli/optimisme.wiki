Welcome to the optimisme wiki!

# OPTIMIsation Stochastique en imagerie MultispectralE,


## 1 Introduction
### 1.1 Historical development
The scientific project was at first a french project for young researchers financed by the
Gdr ISIS in 2013. It then continued and extended with the financial support of CNRS
within the project Imag’In in 2015-2016 under the name OPTIMISME for OPTIMIsation
Stochastique en imagerie MultispectralE i.e. Stochatic Optimization in Multispectral
Imagery.
This project focuses on the restoration of two-photon microscopy data. It is composed
of two parts: a theoretical approach and its application to two-photon microscopy data.
In the theoretical part, proximal algorithms have been developed, one of them is based
on a Majorization-Minimization procedure. In the applicative part, the developed algo-
rithms were used to restore two-photon microscopy images. Furthermore this approach
included an analysis of the noise and the non-stationarity of the PSF.
1.2 Abstract
Modern approaches of inverse problems resolution in the field of multi- or hyper-sp
The algorithms provided solve the multispectral
deconvolution problem in two-photon microscopy.
1.2 Abstract
Modern approaches of inverse problems resolution in the field of multi- or hyper-spectral
imaging are based on variational formulations. The goal of this study is to provide a
generalization of parallel methods using recent advances of stochastic optimization, for
the treatment of massive big data. The algorithms provided solve the multispectral
deconvolution problem in two-photon microscopy.
1.3 Scientific issues
The in-vivo observation of a mouse brain by a two-photon microscope leads to direct
images at cellular scales, which are degraded by blur and noise and need restoration.
This problem yields an inverse problem that was targeted by the OPTIMISME project.
The issue of obtaining the PSF of the two-photon microscope was solved by observing
fluorescent micro beads (of diameter 0.5 μm) at different depths. The PSF varies with the
depth (z coordinate). The OPTIMISME-ImageJ plugin implements the Majorization-
Minimization proximal algorithm described in [1] to restore an image that has been
blurred by a known PSF.
1.4 ImageJ
ImageJ is an image processing software dedicated to multidimensional scientific images.
ImageJ can be easily extended adding plugins and scripts. ImageJ web site:
* imageJ homepage 2• [imageJ home page](http://imagej.net/Welcome)