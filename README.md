# Music Structure Analysis Framework - GPL version

> **This repository is obsolete.** [MSAF](https://github.com/urinieto/msaf)
> now includes its own reimplementations of Constrained Clustering (`cc`) and
> SI-PLCA (`siplca`), released under MSAF's MIT license, so there is no need
> to install anything from here. They are in MSAF's `main` branch and will be
> part of its next release (after 0.1.84). This repository is kept only for
> reference, and it is no longer maintained.

This repo is complementary to [MSAF](https://github.com/urinieto/msaf) and it
contains algorithms that were originally published under a GPL license.

## Install

First, download the original [MSAF](https://github.com/urinieto/msaf).
Then, copy `setup.py` into the orignal MSAF folder (overwrite the original `setup.py`).
It might look something like this:
    
    $> cp msaf-gpl/setup.py msaf/

Copy all the algorithms into the original MSAF:

    $> cp -R msaf-gpl/algorithms/* msaf/msaf/algorithms/

Finally (re-)install MSAF, like this:

    $> python setup.py install
    $> pip install -e .

## Boundary Algorithms ##

* Constrained Clustering (Levy & Sandler 2008) (original source code from [here](http://code.soundsoftware.ac.uk/projects/qm-dsp))
* SI-PLCA (Weiss & Bello 2011) (original source code from [here](http://ronw.github.io/siplca-segmentation/))

## Labeling Algorithms ##

* Constrained Clustering (Levy & Sandler 2008) (original source code from [here](http://code.soundsoftware.ac.uk/projects/qm-dsp))
* SI-PLCA (Weiss & Bello 2011) (original source code from [here](http://ronw.github.io/siplca-segmentation/))
