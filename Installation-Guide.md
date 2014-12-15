VoraX follows the standard procedure of installing a Vim plugin: uncompress the vorax archive into $HOME/.vim if you are on a *NIX platform or into $HOME/vimfiles if you are on Windows. If you want VoraX to be available for all users then you may consider installing VoraX in your Vim installation folder. 

You may also use [Pathogen](https://github.com/tpope/vim-pathogen), [vim-addon-manager](https://github.com/MarcWeber/vim-addon-manager), [Vundle](https://github.com/gmarik/vundle) or other similar addons management plugins if you want. It's completely up to you!

However, you need to take care of some dependencies VoraX relies on:

1. Vim 7.3 or above is required. The 501 patch is mandatory. You may check to see if you have this patch using: ```:echo has('patch501')```

2. Your Vim must have ruby support enabled. In order to check this you may execute :version and look for +ruby. The supported Ruby is 1.9.3 or higher, including Ruby 2.0. To check the Ruby version with which your
VIM was compiled, you may run the following command: ```:ruby puts RUBY_VERSION``` CREAM configurations are not supported therefore a plain Vim should be used.

3. Ruby 1.9.3 or higher. It must match however the ruby version with which your Vim was compiled. See above.

4. The ruby vorax gem: ```gem install vorax --no-rdoc --no-ri``` This is just a convenient method to install Vorax prerequisites.

5. A working Oracle client with SqlPLUS, which has to be available in the environment $PATH variable. An instant client with SqlPLUS should be just fine.

6. Ensure you have ``filetype plugin on`` set in your .vimrc file.

**Note**: _Vorax4 is not compatible with its older brother [Vorax3](https://github.com/talek/vorax3-obsolete), so don't expect those two to work together._

### Encoding Considerations

Vorax expects to talk to the target database using Unicode, one reason being related to a lot of ruby logic which expects this encoding. So, it is very important to take care of the following settings:
* NLS_LANG environment variable: it should be defined as ``<lanugage>_<territory>.AL32UTF8``. For example, ``AMERICAN_AMERICA.AL32UTF8`` may be a good choice for English users.
* your Vim must be prepared to use Unicode. Be sure you have the following setting in your .vimrc: ``set encoding=utf-8``
* of course, the font you use should be Unicode aware and must have the right glyphs defined
* if you use the console Vim version, other encoding considerations specific to your terminal might be involved as well

### Linux Notes

Sometimes you need to compile Vim yourself in order to have the right Ruby support embedded into the editor. You may opt for the instructions below:

* get the last Vim sources (you need the Mercurial package):

```text
cd /tmp
hg clone https://vim.googlecode.com/hg/ vim
```

* get Ruby 1.9.3 or Ruby 2.0. Usually I use [rvm](https://rvm.io/). Check their site to see how to install it. Then simply choose the ruby version you'd like to use:

```text
rvm use ruby-1.9.3-p194
```

* compile Vim with ruby support:

```text
cd /tmp/vim/src
./configure --enable-rubyinterp --with-features=huge
make
```

Optionally (but recommended), you may provide the ``--prefix`` argument in order to install Vim in your own location.

* install Vim:

```text
make install
```

### Windows Notes

If your Vim was not compiled with ruby support than you should compile it yourself. Below are the needed steps:

* download and install the last official [Vim](http://www.vim.org) for Windows

* get last Vim sources (you'll need [Mercurial](http://mercurial.selenic.com/wiki/Download))

```text
cd C:\Temp
hg clone https://vim.googlecode.com/hg/ vim 
```

* install [Ruby](http://rubyinstaller.org/) 32bit. It's better to use a destination folder without blanks (e.g. C:/Ruby193). Also, check the "Add Ruby executables to your PATH" option.

* install [Ruby Development Kit](http://rubyinstaller.org/downloads/). Check the installation instructions [here](https://github.com/oneclick/rubyinstaller/wiki/Development-Kit).

* compile Vim (GUI version). Assume that DevKit was installed in C:\Devkit:

```text
cd C:\Temp\vim\src
c:\Devkit\devkitvars.bat
```
If Ruby1.9.3 was installed in C:\Ruby193, the compilation command is:
```text
make -f Make_ming.mak gvim.exe RUBY="C:/Ruby193" RUBY_VER=19 RUBY_VER_LONG=1.9.1 DYNAMIC_RUBY=yes FEATURES=HUGE
```

If Ruby 2.0 is used (assuming it was installed in C:\Ruby200) then the compilation command is:
```text
make -f Make_ming.mak gvim.exe RUBY="C:/Ruby200" RUBY_VER=20 RUBY_VER_LONG=2.0.0 DYNAMIC_RUBY=yes FEATURES=HUGE
```

* copy/overwrite ```gvim.exe``` to the folder were the Vim is installed. It's also a good idea to bring the last version of the runtime files (C:\Temp\Vim\runtime).

### MAC OS Notes

By default, MacVim is compiled with Ruby 1.8.7 support therefore Vorax cannot work with this old Ruby. However, there's always the option of manually compiling MacVim from sources. Please note that when installing MacVim with ``brew`` it compiles by default with system ruby, which is 1.8, and doesn't see rvm's ruby. This is a known issue, see [rvm's site](https://rvm.io/integration/vim).

The detailed building guide may be found [here](https://github.com/b4winckler/macvim/wiki/Building).

You may find additional details about installing and working with Vorax on a MacOS environment on this nice [blog post](http://iseetheline.ru/en/vorax/).

**Note**: _thanks to [Pavel Popov](https://github.com/schmooser) for the above remarks on MAC OS._

### Cygwin Notes

For the moment, there's no support for Cygwin in Vorax4.