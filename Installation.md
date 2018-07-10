# Installation

## On MacOS -- notes by James G

These notes describe my installation. I have a homebrew install of Python 3 but not conda. Refer to original installation notes at <https://github.com/ProfHoekstra/bluesky/wiki/Installation> for further details.

```bash
pip3 install numpy scipy matplotlib pyopengl-accelerate msgpack zmq
```

The original notes included `pyqt`, `pyopengl-acclerate`, and `pygame` in the above list. Those failed to install on my system. For the first, I did

```bash
brew install pyqt
```
which installed `python@2` as a dependency.

For the other two, it turns out you need some other components. Install the Xcode components (I think these are lost every time you upgrade MacOS), then: 
```bash
brew cask install xquartz
brew install sdl
pip3 install pygame
```
To be honest, I don't know which, if any, of these is necessary. `pyopengl-accelerate` refused to install with `pip3`, but
```bash
pip install pyopengl-accelerate
```
(which runs under Python 2) did not complain. Good grief.




 



