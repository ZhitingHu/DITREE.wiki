## Pre-requisites
  * [[Petuum|http://petuum.github.io/]] Bösen key-value store
  * Google protobuf library

## Installation
  * [[Install Petuum Bösen|https://github.com/petuum/bosen/wiki/Installation]]
  * See [[Petuum tutorial|https://github.com/petuum/bosen/wiki]] for Petuum setting-up
  * Install protobuf library under `third_party/`

(run the following cmd to install protobuf)

    unzip protobuf-2.4.1.zip
    cd protobuf-2.4.1
    ./configure --prefix={path-to-third_party}/
    make & make install

  * Specify `PETUUM_ROOT` in `Makefile` according to your setting
  * Run `make all` to compile

## Running
  * An example dataset is under `data/pnas`
  * The script to run on the pnas data is `script/train_pnas.sh`
    - Petuum Bösen is configured in the script
  * The training script takes another two configuration files as input
    - The model parameters are specified in `models/pnas/model.prototxt`
    - The solver (training) parameters are specified in `models/pnas/solver.prototxt`
    - Specify `snapshot_prefix` in `models/pnas/solver.prototxt` according to your setting
    - Please see `src/proto/ditree.proto` for the details of configuration
  * Run `run script/train_pnas.sh`

## Output
When training, the program will print like this 

    E1029 22:56:37.347255 20828 solver.cpp:914] Test,Epoch 4,Iter 68,Time 72.9826,Loglikelihood 3024.04
    E1029 22:56:37.650256 20828 solver.cpp:914] Test,Epoch 4,Iter 69,Time 73.2449,Loglikelihood 2976.33
    I1029 22:56:37.926868 20828 solver.cpp:227] Tree size: 44
    I1029 22:56:37.927268 20828 tree.cpp:1244] 
    0 (0,0): 1 2 3 22 
    1 (0,1): 4 5 23 
    4 (1,4): 10 11 26 
    ...
    