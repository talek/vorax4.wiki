In Vorax, a quite often task is to open the definition behind a database object. Maybe you want to look at how the object was created or maybe the goal is to change its definition. Whatever the reason is, Vorax provides a very simple command for this task:

```vim
:VORAXEdit <object_type> [<owner>.]<object_name>
```

The ``<object_type>`` may be a ``PACKAGE``, a ``TABLE``, a ``TYPE_SPEC`` etc. Usually, the ``<object_type>`` is a sub-set of the valid types known to work with the Oracle package DBMS_METADATA. The ``<object_name>`` is the Oracle object you want to open and, very important, its type must match the provided ``<object_type>``. Both, ``<object_type>`` and ``<object_name>`` have completion support.

The type of Vim buffer into which the definition is loaded is different according to the type of the opened object. Here, two Vorax settings are important: ``g:vorax_plsql_associations`` and ``g:vorax_sql_associations``. These are Vim dictionaries, having as key the ``<object_type>`` and, as value,  the file extension. Everything in ``g:vorax_plsql_associations`` refers to PLSQL buffers, everything in ``g:vorax_sql_associations`` refers to SQL buffers. If an object type is not found in these two global variables then the value form ``g:vorax_sql_script_default_extension`` is used. So, these settings can be used to tailor the buffer/file names so that to use your own file extensions. Many companies also enforce some naming conventions for these files therefore you'll need to change these settings accordingly.

The most important thing you need to take care when using this command is that, when a file with the same name which Vorax would use to open a database object definition DOES exist in the current directory, then the local file is loaded instead of the actual database definition. This is not a bug, but a feature. Usually, if you use a source repository system then you should always rely on the file from the repository and not on the definition from the database. Of course, there are times when you want to get the definition from the database, in which case you have to use the ``VORAXEdit!`` command. Did you notice the trailing "!"? If you use the "bang!" version of ``VORAXEdit``, then the definition form the database will always overwrite any local file which might exist in the current folder. In both situations, with "!" and without, ``VORAXEdit`` will display a warning when a local file with the same name exists. 

If you want to get rid of the warning messages you may simply disable them using ``g:vorax_edit_warning``.

In case you want to create a new database object, you may use ``:VORAXNew <type> <name>`` command. The ``<type>`` is the database object type and the ``<name>`` is the name of the object. The name is optional and if it's not provided you'll be asked to. This command will open a new Vim buffer having the name of the database object to be created and the file extension corresponding to ``g:vorax_plsql_associations`` or ``g:vorax_sql_associations``. As soon as this buffer is opened, a user defined function can be invoked, of course, if there's any defined. The signature of this function must be:

```vim
function VORAXAfterNewDbObject(type, object)
  
endfunction
```
You may use this hook in your ``.vimrc`` file to expand your custom templates or do anything you consider useful for this particular scenario.