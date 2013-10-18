Does it happen to find yourself looking at a column from a dictionary table, or maybe at a system package name, etc. and not to know what does it mean? If the answer is YES then keep reading.

One of the best things of Oracle is its extensive documentation. When you're in doubt about something related to your Oracle code, the next natural move is to go straight to the Oracle official documentation. Every good DBA or database developer knows exactly where to look into. There are a few "books" which are the most frequently used like _"The Oracle Database Reference"_, _"The SQL Reference"_, _"The Database PL/SQL Packages and Types Reference"_, etc. Without knowing exactly where to search into, it's quite easy to get lost in all that documentation. Of course, Oracle provides an online search feature, which gives you the exact spots where the term you're interested in is located. However, it doesn't work without an internet connection and it may be slow at times. Without an offline search capability the whole Oracle Documentation package stored on your disk doesn't help so much, really!

In order to bring more speed and efficiency, Vorax provides an easy way to look-up for something within your offline HTML documentation. 

First of all, you need to download the documentation package from the Oracle web page. Currently these documentation packs can be downloaded [here](http://www.oracle.com/technetwork/database/enterprise-edition/documentation/index.html), but pay attention that Oracle is not very consistent with these links and it may happen to change them without any notice. However, usually it is a big archive with all the documentation for a particular version. You may also need to have a valid OTN account in order to have permission to download it. 

As soon as you have the archive, unzip it somewhere on your disk. Then all these HTML files must be indexed using the following command:

```
:VORAXDocIndex [path_to_your_oracle_html_doc]
```

Usually, the documentation pack is huge and I doubt is anybody interested in all that content. That's why, Vorax will index just the books provided in the ``g:vorax_oradoc_index_only`` variable. By default, this variable is initialized as an array having the following elements:
* "Database SQL Language Reference"
* "Database Reference"
* "Database PL/SQL Packages and Types Reference"
* "Database Error Messages"

All above are in fact prefixes used by Vorax indexer to match the book name. So, in short, only those books with names starting with one of the elements in the ``g:vorax_oradoc_index_only`` array are indexed. 

If you want to add more titles, you need to know what other books are available in your documentation pack. You may use the following command to find this:

```
:VORAXDocBooks [path_to_your_oracle_html_doc]
```

If you need to index all the content, then it's enough to unlet the ```g:vorax_oradoc_index_only``` variable.

As soon as the documentation is indexed we can start searching directly from Vorax. You can manually provide a term using the ```:VORAXDocSearch``` command. If you do not provide any argument to this command, Vorax will ask you what do you want to search for, otherwise the provided parameter will be used as a search term.
Another way of searching is using the word under cursor, when the ``K`` key is pressed. The ``K`` mapping is available only in Vorax sql/plsql buffers, or into the output window.

The result of your search is displayed in a special window along with the containing book. Within this window you can:

* navigate to the item you think is the most relevant
* opening the documentation for a found item using ``Enter`` or ``o``. 
* closing the window using ``q``.

The maximum number of search results is configurable via the ``g:vorax_oradoc_max_results`` variable. By default it's 30.

You may control the layout of the Oracle documentation window with the following variables:
* ``g:vorax_oradoc_win_style``: can be ``horizontal`` or ``vertical``
* ``g:vorax_oradoc_win_side``: if the window style was defined as "horizontal" then the valid values are ``top`` or ``bottom``. If the window style is "vertical", then you may choose between ``right`` or ``left``
* ``g:vorax_oradoc_win_size``: the size of the documentation window

By default, Vorax doesn't know how to open the target documentation file because this is done differently based on the OS platform and user preferences: some prefer Firefox, others Chrome and some freaks, IE. So, Vorax will let the user to tell how the documentation file is supposed to be opened, by defining the ``g:vorax_oradoc_open_cmd``. The ``%u`` substitution variable is used to merge the documentation file path into the defined command. For example:

```text
let g:vorax_oradoc_open_cmd='"C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" file://%u'
```

will open the documentation file using Chrome.

Or, if you are in tmux (my favorite):

```text
let g:vorax_oradoc_open_cmd='tmux new-window "w3m %u"'
```
This means, a new tmux window will be created with a w3m browser having the documentation file loaded. That's very convenient because you don't have to leave the terminal window.