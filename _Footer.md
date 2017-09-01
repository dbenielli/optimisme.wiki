1.3 Scientific issues
The in-vivo observation of a mouse brain by a two-photon microscope leads to direct
images at cellular scales, which are degraded by blur and noise and need restoration.
This problem yields an inverse problem that was targeted by the OPTIMISME project.
The issue of obtaining the PSF of the two-photon microscope was solved by observing
fluorescent micro beads (of diameter 0.5 μm) at different depths. The PSF varies with the
depth (z coordinate). The OPTIMISME-ImageJ plugin implements the Majorization-
Minimization proximal algorithm described in [1] to restore an image that has been
blurred by a known PSF.