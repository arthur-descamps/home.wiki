Welcome to the Arthur's wiki!

The goal of that wiki is to list how to and guides plus link them to other content in a way that can easily be fork-able by others :) 

= Tutorials =



= Projects =



= Cheat sheets =
== Linux ==
* List files present in a directory and show their permissions <code>ls -l</code>
* Change owners of a file 
```bash 
sudo chown [new_owner_user_name]:[new_owner_group_name] [file_you_want_to_change_the_owner]
```


Exemple : 
<blockquote> <code>sudo chown chronograf:chronograf chronograf-v1.db</code> </blockquote>

* Change permissions of a file 
<blockquote> <code>sudo chmod go-r chronograf-v1.db</code> </blockquote>

Exemple : 
<blockquote> <code>sudo chmod go-r [file_you_want_to_change_the_permisions]</code> </blockquote>
** <code>g</code> '''for group'''
** <code>o</code> '''for others'''
** <code>-r</code> '''for removing write permission'''
** <code>chronograf-v1.db</code> '''here, the file concerned'''




