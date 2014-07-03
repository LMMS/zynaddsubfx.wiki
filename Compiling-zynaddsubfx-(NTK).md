# Draft
### Dependencies

The following dependencies should be met before compiling LMMS:
 > **Ubuntu users**:  Warning, there are unresolved compilation issues with Ubuntu 12.04.  If you encounter issues please try on a newer Ubuntu version.

 1. NTK
```sh
cd
git clone git://git.tuxfamily.org/gitroot/non/fltk.git ntk
cd ntk
./waf clean
./waf configure --prefix=$HOME/ntk
./waf install --destdir=$HOME/ntk
```
(todo)

## Building on Linux



