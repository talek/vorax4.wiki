Every decent Oracle IDE has a database explorer which may be used to navigate through the database objects in an hierarchical way. Vorax provides such a feature as well. 

The following key mappings are relevant in the context of the database explorer:
* ``<Leader>ve`` - Toggle the explorer window. ``ve`` stands for "Vorax Explorer".
* ``m`` - Invokes the contextual menu for an explorer node.
* ``o`` or ``ENTER`` - Edit the object definition or expand/collapse a category 
* ``R`` - Refresh the database explorer.
* ``<Leader>d`` - describe the selected database object
* ``<Leader>D`` - verbose describe the selected table

The database explorer may be configured using the following global variables:
* ``g:vorax_dbexplorer_force_edit``: whenever or not to get the object definition directly from the database or, if a local file matching the object name exists, to open that file instead (default value). Please [see](https://github.com/talek/vorax4-beta/wiki/Edit-Database-Objects) ``VORAXEdit`` vs. ``VORAXEdit!``.
* ``g:vorax_dbexplorer_exclude``: a Vim style regular expression which may be used to filter the categories some might not be interested in.
* ``g:vorax_db_explorer_side``: where to layout the database explorer window: ``left`` or ``right``. By default it's ``left``.
* ``g:vorax_db_explorer_size``: the size of the explorer window. The default value is ``30``.

Support for registering custom explorer plugins is under development.