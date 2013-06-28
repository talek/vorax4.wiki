It's hard to imagine any tuning tasks without having the possibility to peek at the explain plan of a long running query. Usually it is the first thing we are looking at in order to grasp an idea of how the statement is actually executed.

When it comes to explaining a SQL statement, there are two main approaches: 
* get a detailed plan which involves executing the statement. This would be the real execution plan which is usually obtained using ``DBMS_XPLAN`` package.
* get an estimated plan which may or may not be the real execution plan, with information about how the optimizer is intending to execute the statement, but without actually running it. It's the typical case of "AUTOTRACE TRACEONLY EXPLAIN" SqlPlus command.

Taking into consideration the above use cases, Vorax implements the two approaches. Basically you can get:
* the real execution plan. The default keymap is ``<Leader>x``
* the estimated execution plan. The default keymap is ``<Leader>X``

"X" stands for "eXplain".

You may further adjust the real execution plan obtained via DBMS_XPLAN by providing your own format, specified into the ``g:vorax_xplan_format`` variable. Its value should match a valid value of the "format" argument of the DBMS_XPLAN.DISPLAY_CURSOR function. The default value is ``ALLSTATS LAST``.