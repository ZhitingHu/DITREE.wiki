## Pre-requisites
  * [[Petuum|http://petuum.github.io/]] Bösen key-value store
  * Google protobuf library

## Installation
  * [[Install Petuum Bösen|https://github.com/petuum/bosen/wiki/Installation]]
  * Install protobuf library under `third_party/`

run the following cmd to install protobuf   

    unzip protobuf-2.4.1.zip
    cd protobuf-2.4.1
    ./configure --prefix={path-to-third_party}/
    make & make install

  * Specify `PETUUM_ROOT` in `Makefile` according to your environment
  * Run `make all` to compile