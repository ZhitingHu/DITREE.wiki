## paper

[[Large-scale Distributed Dependent Nonparametric Trees|http://jmlr.org/proceedings/papers/v37/hu15.html]]<br/>
Zhiting Hu, Ho Qirong, Avinava Dubey, Eric Xing <br/>
Proceedings of The 32nd International Conference on Machine Learning, pp. 1651–1659, 2015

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

  * Specify `PETUUM_BOSEN_ROOT` in `Makefile` according to your setting
    - e.g., `PETUUM_BOSEN_ROOT = /home/{username}/petuum/bosen`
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
  * Run `sh script/train_pnas.sh`

## Output
When training, the program will print like this 

    E1029 22:56:37.347255 20828 solver.cpp:914] Test,Epoch 4,Iter 68,Time 72.9826,Loglikelihood 3024.04
    E1029 22:56:37.650256 20828 solver.cpp:914] Test,Epoch 4,Iter 69,Time 73.2449,Loglikelihood 2976.33
    I1029 22:56:37.926868 20828 solver.cpp:227] Tree size: 44
    I1029 22:56:37.927268 20828 tree.cpp:1244] 
    0: 1 2 3 22 
    1: 4 5 23 
    4: 10 11 26 
    ...
    I1029 22:56:37.928767 20828 vertex.cpp:378] 0 (2838.62): cell:0.935766 human:0.160801 cells:0.117109 receptor:0.0945259 line:0.0669074 surface:0.0660546 antigen:0.0574656 expression:0.0508182 cycle:0.0496692 differentiation:0.0452356 
    I1029 22:56:37.929962 20828 vertex.cpp:378] 1 (3454.04): theory:0.491675 mechanism:0.360576 model:0.235688 studies:0.232075 action:0.182824 properties:0.171705 theorem:0.163404 note:0.150056 systems:0.139196 general:0.130713

Here:
  * `Tree size` is the number of nodes in the tree
  * `0: 1 2 3 22` denotes node `0` has 4 children nodes `1`, `2`, `3`, and `22` 
  * `0 (2838.62): cell:0.935766 human:0.160801 cells:0.117109 ...` is the top words of node `0`, e.g., word `cell` has probability `0.935766`; `2838.62` is the mass of node `0`.

### Terminating model training

The Petuum app runs in the background, and outputs its progress to standard error. If you need to terminate the app before it finishes, just run

    ./scripts/kill_ditree.sh machinefiles/localserver