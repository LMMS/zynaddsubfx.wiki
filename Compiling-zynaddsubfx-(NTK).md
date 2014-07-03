# Draft

## Dependencies
The following dependencies should be met before compiling LMMS:
 > **Ubuntu users**:  Warning, there are unresolved compilation issues with Ubuntu 12.04.  If you encounter issues please try on a newer Ubuntu version.

1. Grab the prepackaged build dependencies

    ```sh
    sudo apt-get install build-essential pkg-config cmake libx11-dev \
    libfontconfig1-dev libfxt-dev libcairo2-dev libjpeg-dev git 
    ```

1. Compile NTK using `waf`
   
    ```sh
    cd
    git clone git://git.tuxfamily.org/gitroot/non/fltk.git ntk
    cd ntk
    ./waf clean
    ./waf configure --prefix=$HOME/ntk
    ./waf install --destdir=$HOME/ntk
    ```

1. Add NTK to the `$PATH` (fixme)

    ```sh
    $PATH=${PATH}:$HOME/ntk/usr/local/bin
    ```

(todo)

## Building on Linux



