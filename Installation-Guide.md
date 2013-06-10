VoraX follows the standard procedure of installing a Vim plugin: uncompress the vorax archive into $HOME/.vim if you are on a *NIX platform or into $HOME/vimfiles if you are on Windows. If you want VoraX to be available for all users then you may consider installing VoraX in your Vim installation folder. 

You may also use Pathogen, vim-addon-manager, Vundle or other similar addons management plugins if you want. It's completely up to you!

However, you need to take care of some dependencies VoraX relies on:

1. Vim 7.3 or above is required. The 501 patch is mandatory. You may check to see if you have this patch using: ```:echo has('patch501')```

2. Your Vim must have ruby support enabled. In order to check this you may execute :version and look for +ruby. The supported Ruby is 1.9.3 or higher, including Ruby 2.0. To check the Ruby version with which your
VIM was compiled, you may run the following command: ```:ruby puts RUBY_VERSION``` CREAM configurations are not supported therefore a plain Vim should be used.

3. Ruby 1.9.3 or higher. It must match however the ruby version with which your Vim was compiled. See above.

4. The ruby vorax gem: ```gem install vorax --no-rdoc --no-ri``` This is just a convenient method to install Vorax prerequisites.

5. A working Oracle client with SqlPLUS, which has to be available in the environment $PATH variable. An instant client with SqlPLUS should be just fine.

**Note**: _Vorax4 is not compatible with its older brother Vorax3, so don't expect those two to work together._

### Linux Notes

Sometimes you need to compile Vim yourself in order to have the right Ruby support embedded into the editor. You may opt for the instructions below:

* get the last Vim sources (you need the Mercurial package):

```
cd /tmp
hg clone https://vim.googlecode.com/hg/ vim
```

* get Ruby 1.9.3 or Ruby 2.0. Usually I use [rvm](https://rvm.io/). Check their site how to install it. Then simply choose the ruby version you'd like to use:

```
rvm use ruby-1.9.3-p194
```

* compile Vim with ruby support:

```
cd /tmp/vim/src
./configure --enable-rubyinterp --with-features=huge
make
```

Optionally (but recommended), you may provide the ``--prefix`` argument in order to install Vim in your own location.

* install Vim:

```
make install
```

### Windows Notes

### MAC OS Notes

For the moment, Vorax doesn't work with MacVim due the fact that it sees only system's Ruby 1.8.7. However, there's always the option of installing a plain vim using:

```brew install vim```

**Note**: _thanks to [Pavel Popov](https://github.com/schmooser) for the above remarks on MAC OS._