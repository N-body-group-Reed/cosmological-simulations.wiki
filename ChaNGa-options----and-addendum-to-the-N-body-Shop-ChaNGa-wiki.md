# ChaNGa options 

## that are not on the N-body Shop ChaNGa wiki

Below italics indicate the ChaNGa option.


### STAR FORMATION (SF)

_bStarForm_ = 0

"b" indicates binary, i.e. 0 indicates that SF is turned off.

_dOverDenMin_ = 20

"d" indicates a non-integer number.  More work needs to be done to explain the meaning of this option and a benchmark for its value

_dPhysDenMin_ = 0.1

"d" indicates a non-integer number.  More work needs to be done to explain the meaning of this option and a benchmark for its value

_dStarEff_    = 0.3333

"d" indicates a non-integer number.  More work needs to be done to explain the meaning of this option and a benchmark for its value

### FEEDBACK

_bFeedBack_ = 0

"b" indicates binary, i.e. 0 indicates that stellar feedback (versus AGN feedback) is turned off.

_achIMF_    = Kroupa01

"ach" prefix has a specific meaning, but more work needs to be done to explain it.  IMF means initial mass function. The values for this option are labeled with the names of papers.  More papers can be found in the code "feedback.cpp." Other IMFs are:

     Kroupa93

     Chabrier

_iNSNIIQuantum_ = 0

"i" indicates an integer.  More work needs to be done to explain the meaning of this option and a benchmark for its value

dESN = 1e+50

"d" indicates a non-integer number.  ESN stands for energy of the supernovae. The units are ergs. 

More work needs to be done to explain the meaning of this option and a benchmark for its value

_bSmallSNSmooth_ = 1

SN stands for supernovae.

More work needs to be done to explain the meaning of this option.

_bShortCoolShutoff_ = 0

More work needs to be done to explain the meaning of this option.