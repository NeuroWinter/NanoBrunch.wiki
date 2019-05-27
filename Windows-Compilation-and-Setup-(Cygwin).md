# Cygwin Setup
This process is a little hands on so be prepared to _delete_ the cygwin folder if you mess up.

I'm using the [32Bit Version Here](https://cygwin.com/setup-x86.exe) because a lot of old programs only work with such.

Select "Install From Internet" on the first dialog, next root directory should be _"C:\cygwin"_, next local package directory shouldn't matter but mine is _"C:\Users\Username\Downloads"_, next just use "Direct Connection" and then select the first download mirror. After that you'll be prompted to select some packages to install into cygwin.

This is my current Cygwin package setup:
![cygwin setup](http://compression.club/VariousFractal/Boojum/cygwin-setup-for-nanobrunch.png)

# Compile NanoBrunch
After you download NanoBrunch with either git (You need to also install that yourself that on Cygwin setup)
or from the main link [here](https://github.com/NeuroWinter/NanoBrunch/archive/master.zip), drop the unzipped folder into the _"C:\cygwin\home\Username"_ path and cd into the NanoBrunch folder.

Next run `cmake CMakeLists.txt` if that worked without any errors like "Cannot Find ImageMagick or MAGICK++" then you're looking good! If you got any of those errors please hit us up so I can hunt down those pesky bugs for you.

The next step is to run `make`, you should now see "NanoBrunch.exe" in your folder 👽

Last but not least for now you probably will have to move your _"C:\cygwin\usr\local\etc\ImageMagick-6"_ folder into the _"C:\cygwin\etc"_ folder so that the new path will be _"C:\cygwin\etc\ImageMagick-6"_. 
This is a bug that will hopefully be remedied in the future, I think it has something to do with the fact I had to install the Cygwin package "libmgick-devel" in order for the CMakeLists.txt to find Magick++