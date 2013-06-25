In order to describe a database object, Vorax provides the following methods:

* the BASIC describe (the output from the SqlPlus DESC command): applies to tables, views, procedures, functions, packages and types.
* a VERBOSE describe: applies just to tables and it gets a lot of information about: comments, constraints, indexes, parent-child relationships, the tablespace the table belongs to, etc. 

The default key mappings are:
* ``<Leader>d`` for a BASIC describe
* ``<Leader>D`` for a VERBOSE describe

"D" stands for "Describe" therefore it shouldn't be a problem to memorize it. By default, these mappings are available in all SQL and PLSQL buffers, as well as into the Vorax output window. They describe the identifier under the cursor.

The describe feature is also available via the ``:VORAXDesc`` command which expects as argument the object name to be described. The bang version, ``:VORAXDesc!``, may be used to get the verbose description of a table. Both versions supports completion for the object name.
