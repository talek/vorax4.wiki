The first thing you'll usually do after you start Vorax is to connect to a target database. There is a simple command just for this:
```vim
:VORAXConnect <connect_string>
```

For example, you may use:
```vim
:VORAXConnect scott/tiger@db
```

If you don't provide the password or the database you want to connect to, Vorax will ask for the missing information.

In Vorax4 you can also define the ``VORAXBeforeConnect()`` and ``VORAXAfterConnect()`` hooks. These are just functions which are usually defined in your .vimrc and they are called right before/after a ``:VORAXConnect`` command was invoked. In these functions you may embed logic relevant for various connection profiles. For example, if you want to display a confirmation message for every connection which is made using an ADMIN user, you may use the following hook:

```vim
function! VORAXAfterConnect(user, db, role)
	if a:user ==? 'ADMIN'
		call confirm("Do you promise you'll be a nice guy?", "&Yes")
	endif
endfunction
```

Here, we used the VORAXAfterConnect hook because it is invoked only if the connection succeeds. 

However, there are cases when we need to do something just before connecting. For example, one might want to CD to a specific folder before connecting to a database. Why before and not after? Well, because if we CD before, the SqlPlus buddy process will be started from that directory, so you'll have easy access to the SQL files from that directory. Niceee, isn't it?

Pay attention to the following differences between the BEFORE and AFTER hooks:
* in the BEFORE hook, the "user", "db" and "role" arguments are computed from the provided connection string.
* in the AFTER hook, the "user", "db" and "role" arguments are computed after the connection is made and they are provided by the SqlPlus session itself.
* if you are using OS authentication (e.g. / as sysdba) the "user" and the "db" arguments within the BEFORE hook will be empty. However, they will be accessible into the "AFTER" hook.
* the BEFORE hook is always executed, the AFTER hook just for successful connections.
* in a BEFORE hook you can't access the database since you're not connected yet. However, this is allowed in an AFTER hook. 

For example:
```vim
function! VORAXAfterConnect(user, db, role)
	let data = vorax#sqlplus#Query("select sys_context('userenv', 'instance_name') from dual;")
	call vorax#output#Spit("Hey! You're on " . data.resultset[0][0][0])
endfunction
```

Another interesting thing you'll notice is that Vorax status-line will display the USER@DB info in a different color, taking into consideration the type of connection: regular or as SYSDBA. Usually, the SYSDBA connections are shown in red. Of course, this may be changed if one choose to implement it's own Vorax status-line, via ``g:vorax_output_window_statusline``.