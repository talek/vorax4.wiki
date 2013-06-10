The first thing you'll usually do after you start Vorax is to connect to a target database. There is a simple command just for this:
```
:VORAXConnect <connect_string>
```

For example, you may use:
```
:VORAXConnect scott/tiger@db
```

If you don't provide the password or the database you want to connect to, Vorax will ask for the missing information.

In Vorax4 you can also define a ```VORAXAfterConnect()``` hook. This is a function which is usually defined in your .vimrc and it is called right after a ```:VORAXConnect``` command was invoked. In this function you may embed logic relevant for various connection profiles. For example, if you want to display a confirmation message for every connection which is made using an ADMIN user, you may use the following hook:

```
function! VORAXAfterConnect()
	let info = vorax#sqlplus#Properties()
	if info['user'] ==? 'ADMIN'
		call confirm("Do you promise you'll be a nice guy?", "&Yes")
	endif
endfunction
``` 