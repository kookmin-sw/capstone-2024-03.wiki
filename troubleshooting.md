* [0] probably another instance of uWSGI is running on the same address (0.0.0.0:80). 

or

* [0] bind(): Address already in use [core/socket.c line 769]

> lsof -i -P -n | grep uwsgi

> kill -9 {pid}