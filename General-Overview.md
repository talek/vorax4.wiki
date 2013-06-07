VoraX is a simple yet powerful IDE for Oracle databases that relies on the widely known SqlPLUS which is actually used to connect to the database, to execute SQL statements and to get the results back. Nonetheless, this interaction is hidden from the user who just uses his/her Vim environment without knowing that, behind, a SqlPLUS process does all the work.The big advantage of this approach is that almost all SqlPLUS commands may be used without a problem. 

You will be able to format columns, set pagination, autotrace queries etc. Basically, everything you used to type on your SqlPLUS prompt is guaranteed to work in VoraX, except maybe for some exotic cases (e.g. using vim in console mode, having the EDITOR set to a terminal editor and executing the "ed" sqlplus command... who needs that anyway?). 

The other advantage is that you'll get an efficient Oracle IDE with a very small footprint. For Oracle DBAs this is huge because they don't need heavy tools with a lot of features they never use. Hence, the fact that VoraX may be used within a regular console makes it suitable for server environments.

The main reasons which motivate us to develop this plugin are:
* the power of Vim editor. When applied to Oracle development or database administration it brings a lot of efficiency and fun.
* the need for a cross platform tool. Vim is available on many platforms which means you're free to use it on any OS you like.
* availability as a console IDE. Having a shiny IDE on a slow SSH connection doesn't sound so good, does it?
* having an IDE with a small footprint. VoraX is nothing but a collection of VimL and Ruby scripts provided as a Vim plugin. We hope VoraX will consume as less resources as possible.
* the dream of an improved SqlPLUS environment. I know a lot of guys (including me) who use SqlPLUS a lot, even for complex tasks. On the other hand, its limitations are quite annoying: we want good code completion, pretty print output and so on. We cannot get rid of SqlPLUS because we still think it's a great tool, but we can make it better. This is another goal of VoraX.

VoraX stands for Vim ORAcle eXtension.

### Features

Below are some of the features Vorax is endowed with:
* Advanced code completion;
* Folding PL/SQL code;
* Pretty print output. You may switch to a vertical columns layout or to a compressed format. In a compressed layout all columns width are re-sized according to the length of the contained data.

The following are coming, so stay tuned:
* A database objects browser. You may browse tables, views, packages and so on. The options available for every type of object may be extended through custom plugins;
* Connection profiles. VoraX allows to store various connection strings, including the corresponding passwords. All these passwords are protected using a master password.
* Support for editing and compiling PL/SQL modules like packages, types, procedures and functions.
* Convenient key mappings for: describe object under cursor, execute current statement, etc.
* Built-in HTML Oracle documentation search.

### Architecture

VoraX is based on SqlPLUS to interact with the database. Every statement you
execute using VoraX is actually run by a hidden SqlPLUS process. When VoraX is
initialized a SqlPLUS process is started in background. Then VoraX
communicates with this process by sending commands and grabbing the
corresponding output.

In order to be able to implement this kind of interaction, VoraX uses Ruby
language. Even we'd like to have a pure VimL implementation, this isn't yet
possible. However, we tried to limit the development of VoraX features in Ruby 
as much as possible and use VimL instead. Nevertheless, processing html output, 
writing and parsing Oracle grammars for code completion and other complex 
tasks are still written in Ruby.