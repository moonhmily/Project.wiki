# This is a redis tool.

Now,it is 1.0.0v.
The Usage is very simple.


    Usage: usage:redis_tool.py [options] --event=dump|restore

    Options:
    --version             show program's version number and exit
    -h, --help            show this help message and exit
    -H 10.21.3.3, --host=10.21.3.3
                        target redis hostname or ip
    -p 6379, --port=6379  target redis port
    -a AUTH, --auth=AUTH  target redis password
    -e dump|restore, --event=dump|restore
                        dump or restore
    -f FILE, --file=FILE  dump or restore file
    -d DB, --db=DB        target redis db num
