# Welcome!
Are you a new COMET researcher to join Tim & Juliet's InSAR cult? Or are you a LiCS service user who has just stumbled (somehow) upon these helper scripts and instructions? Well, I am here to write myself semi-coherent instructions here in the Wiki and also remind myself what helpful scripts I have crafted. These ramblings may, in turn, guide you through the scary world of InSAR and provide thoughtful insight into LiCSAR, LiCSBAS and other COMET scripts (e.g. GBIS). Alternatively, you will leave here more confused than you started and wishing I had not attempted to create another standard instruction set.

Before I get started, all this Information has been learnt from people in the PhD office and their predecessors. Dr Jess Payne and Dr Andrew Watson have passed on a [useful collection of instructions and scripts](https://github.com/eejap/ica_scripts).
[useful collection of instructions and scripts](https://github.com/eejap/ica_scripts)
Dr Pedro Espin Bedon, Stijn Vleugels, Muhammet Nergizci, John Condon, and Xuseong Zang have all been of help in understanding various COMET Softwares and provided me with many useful scripts along the way :)

# The COMET InSAR software ecosystem
As you hopefully learnt at the [COMET InSAR workshop](https://comet.nerc.ac.uk/comet-insar-training-workshop-2025/), InSAR is used to measure phase changes in radar images. For COMET, we use radar images from polar-orbiting satellites to measure the phase change due to ground deformation. The whole COMET system is currently based on Sentinel-1 radar images, which are split into [geographical frames](https://comet.nerc.ac.uk/COMET-LiCS-portal/) ~250 km by 250 km at a 100 m resolution. Individual phase difference images, or Interferograms, are produced automatically or on demand by **LiCSAR**. With a strong network of interferograms between many shared radar images, we can run an inversion to find the deformation timeseries for each pixel. The software we use for this is **LiCSBAS**. Atmospheric noises are often strongly present in our LiCSBAS data, so we sometimes use ICA to isolate the deformation signal. The official COMET code for this is **LiCSAlert**, but I use my own scripts called **ICA-Atacarma-LiCS**. Finally, when we have your cleaned-up deformation, either in timeseries or interferogram form, we want to gain some geophysical understanding about the deformation source. For this, we run Bayesian Inversions for various sources using **GBIS**

## LiCSAR

## LiCSBAS

## ICA

## GBIS