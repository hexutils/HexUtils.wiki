# Installing the framework

Follow these instructions if you are installing these tools on **LXPLUS** or a similar service which has CMSSW releases available. Otherwise, simply clone this repository into your working area, compile, and read on. 

1. Copy the install.sh locally.
2. Specify the ```CMSSW_release``` you want to use at the top of install.sh. Currently **CMSSW_12_2_0** is recommended.
3. ```source install.sh``` will check out the CMSSW release and HexUtils repository, and build everything.

# Use on a machine without CMSSW or CernVM-FS

If you wish, it is possible to use a Docker or Singluarity image file to load a compatible CMSSW container on your local system. We have available for use standalone and cc7-cvmfs-based images, with the latter being compatible with Parrot to bypass privilege issues associated with accessing /cvmfs through a FUSE module.

# Dependencies

All of these tools can be run outside of a CMSSW environment on any machine. To make sure you are using compatible version fo the required dependencies, please refer to the guidelines below. Note that these versions numbers are consistent with the CMSSW release which is used for code development but are not explicitly required. 

- Python 3.9.6
- ROOT 6.22 (with pyROOT compiled for Python3)
- numpy 1.17.5
- root-numpy 4.8.0
- tqdm 4.62.2 (optional but highly recommended)