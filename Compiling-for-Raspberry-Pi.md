#How to compile JMPX for Raspberry Pi

*Setup*
* Hardware: Raspberry Pi B+
* OS: Raspbian Jessie, version September 2015
* OS Image SHA-1: d8d4880cd0e4f155f343984725d5bd94c1f86023
* JMPX circa 16/Oct/2015

###Option 1: using the command line 

*Install things*
```shell
# sudo apt-get update
# sudo apt-get install qt4-dev-tools
# sudo apt-get install libjack-jackd2-dev
# sudo apt-get install libasound2-dev
# sudo apt-get install libpulse-dev
```

Download JMPX source code ( the most recent is https://github.com/jontio/JMPX/zipball/master ) and extract.
At the command line navigate to the extracted directory.

*Compiling*
```shell
# cd libJMPX
# qmake
# make
# cd ../JMPX
# ln -s ../libJMPX/liblibJMPX.so liblibJMPX.so
# qmake
# make
```

*Run*
```shell
# ./JMPX
```