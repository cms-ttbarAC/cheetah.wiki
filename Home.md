# CWoLa for Hadronic Top/Antitop Tagging (CHEETAH)

The [CWoLa](https://arxiv.org/abs/1708.02949) method is applied to discriminate the hadronic decays of top quarks and antiquarks.

## Getting started

CyMiniAna is setup to generate flat ntuples from C++ framework that can be passed 
into the python framework using [uproot](https://github.com/scikit-hep/uproot).  
The two languages are used because of the tools available in their respective ecosystems: 
C++ (speed, ROOT libraries), Python (advanced ML tools).

## Training Procedure

The author uses a non-CMSSW environment to perform the training using
Keras + Tensorflow / PyTorch.  
As such, the following guidelines reflect the author's setup.  
Ideally, this setup can be easily extended for any user's purpose.

### C++:

Simplify the coding structure by using the same tools as those described in the "Processing Flat Ntupels" (`Event`, `eventSelection`) to generate inputs for training.

- `bin/runML`
- `src/flatTree4ML`
- `src/histogrammer4ML`
  
This should simplify the overall workflow and enable 
users to exploit C++ speed and batch systems without needing to rewrite basic
aspects of the framework.

### Python:

Flat ntuples can be used as inputs for the training.  
The uproot package can load information from the ROOT file
into a Pandas dataframe that is then easily used in the framework.

- `python/runDeepLearning.py`
- `python/deepLearning.py`
- `python/deepLearningPlotter.py`


## Inference Procedure

[LWTNN](https://github.com/lwtnn/lwtnn): Deep learning in C++ (use models generated from python tools in C++)
- `deepLearning.cxx`

A `std::map<std::string,double>` is created where the keys represent the different variables used in the training.
For each AK8, the map is filled with new values and the lwtnn tool predicts the DNN score.

