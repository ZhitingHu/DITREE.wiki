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

## 