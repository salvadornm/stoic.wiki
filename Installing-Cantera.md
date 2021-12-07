## Mac

### Requirements

Install homebrew (recommended)

Then install additional

`brew install python scons boost git libomp`

`(brew --prefix)/bin/pip3 install cython numpy ruamel.yaml`

### Install Cantera

Detailed Instructions to [Compile Cantera](https://cantera.org/install/compiling-install.html)

In summary:

`git clone https://github.com/Cantera/cantera.git`

Cantera uses a programs `scons` to build the executable.

`cd cantera`

`scons build`

`scons install`