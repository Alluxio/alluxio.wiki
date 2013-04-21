## [Thrift](http://thrift.apache.org/) Setup on Mac OS X

1. Grab the latest Thrift distribution (we only support 0.7.0) from http://archive.apache.org/dist/thrift/0.7.0/
2. Install Xcode from the Mac App Store 
3. Launch Xcode, open the Preferences, select Downloads, and install the “Command Line Tools for Xcode” component.
4. Install [Homebrew](http://mxcl.github.io/homebrew/)

Here the commands for Homebrew installation:

    ruby -e "$(curl -fsSkL raw.github.com/mxcl/homebrew/go)"
    brew doctor

Use Homebrew to install autoconf, automake, libtool and pkg-config:

    brew install autoconf automake libtool pkg-config libevent

Use Homebrew to install [Boost](http://www.boost.org/)

    brew install boost

Now build Thrift 0.7.0:

    ./configure --prefix=/usr/local/ --with-boost=/usr/local --with-libevent=/usr/local
    make
