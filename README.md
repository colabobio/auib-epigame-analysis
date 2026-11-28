# Analysis of AUIB epigame dataset

Analysis of the epigame data in the manuscript "App-based Epidemic Game to Model Belief-Behavior Mapping and Cost Incentives in Voluntary Quarantine: A Randomized Controlled Trial" ([medRxiv preprint](https://doi.org/10.64898/2026.01.10.26343836)).

## Instructions

First, download the data from the following zenodo repository:

https://doi.org/10.5281/zenodo.18209231

Put the data files under the ```data/202``` subfolder.

Then, tun the following Jupyter notebooks in order:

* 0-pre-processing
* 1-data-parsing
* 2-descriptive-statistics
* 3-data-models
* 3b-specification-robustness.ipynb
* 3c-prospective-belief-mapping.ipynb
* 4-network-analysis
* 5-post-epigame-feedback-analysis.ipynb

## Creating conda environment

The file requirements.txt list all the packages needed by these notebooks. It is recommended to use conda to create an environment with all this packages. 

First, install miniconda (or anaconda):

https://docs.anaconda.com/free/miniconda/

Clone this repo:

```
git clone https://github.com/colabobio/auib-epigame-analysis.git
```

And the create the environment installing the listed requirements from the conda-forge channel:

```
cd auib-epigame-analysis
conda create --name auib --file requirements.txt --channel conda-forge
```