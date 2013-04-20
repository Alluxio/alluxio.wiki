## [Thrift](http://thrift.apache.org/) Setup on Mac OS X

1. Grab the latest Thrift distribution (currently 0.9.0) from http://thrift.apache.org/
2. Install Xcode from the Mac App Store 
3. Launch Xcode, open the Preferences, select Downloads, and install the “Command Line Tools for Xcode” component.
4. Install [Homebrew](http://mxcl.github.io/homebrew/) 
`ruby -e "$(curl -fsSkL raw.github.com/mxcl/homebrew/go)"`
`brew doctor`



This guide describes how to get Tachyon running locally first, and how to run Spark on Tachyon with HDFS as permanent storage.

## Run Tachyon Standalone

The prerequisite for this part is that you have [Java](https://github.com/amplab/tachyon/wiki/Java-setup/), [Maven](https://github.com/amplab/tachyon/wiki/Maven), [Thrift 0.7].

Download the binary distribution of Tachyon 0.2.0:
 
    $ wget http://tachyon-project.org/downloads/tachyon-0.2.0-bin.tar.gz
    $ tar xvfz tachyon-0.2.0-bin.tar.gz