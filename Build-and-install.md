These build instructions are for Linux. The code also builds for Windows and if you are set up under windows with the MSVC 2015 and later you should be fine.

`fft` depends on several things, which are listed below:
 * CMake is the (meta-)build system (cmake.org)
 * fftw is required for the actual FFT'ing (fftw.org)
 * Boost for handling program options and other things like lexical cast (boost.org).
 * git. You need it to check out the code from github.
 * The gcc c++ tool chain

Talk about standing on the shoulders of giants! Anyway, if you have all these prerequisites set up properly, all you need to do is:
Check out the sources by issuing the following command:
~~~~
$>  checkout svn://svn.code.sf.net/p/cli-fft/code/trunk cli-fft
~~~~
That should leave you with the source tree root at cli-fft (you can of course replace cli-fft with anything you like).
cd to the root of the source tree and create a build directory there:
~~~~
$> mkdir build
$> cd build
~~~~
In the build directory issue
~~~~
$> cmake ../ -DCMAKE_BUILD_TYPE=release
~~~~
If there are any issues with the prerequisites, cmake will tell you about it at this stage. If this goes smoothly, you just have to make:
  $> make
That's it. The binary should now be located in the root of your build tree. You can copy it to somewhere where the system finds it.
Create a directory for your build. I usually create the directory `build` in the project root. Change into that and call cmake:

`$> cmake ..\ -DCMAKE_BUILD_TYPE=release`



To install, just copy the binary someplace where the system finds it (e.g. in your path.). If you build from source and call

`$> make install`

then the binary will be copied to ~/bin