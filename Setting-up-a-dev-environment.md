## Setting up a Development Environment 

    $ git clone git://github.com/clusto/clusto.git
    $ cd clusto
    $ mkdir env
    $ virtualenv env
    $ source env/bin/activate
    $ python setup.py install

At this point, you have a virtualenv populated with the latest clusto code. Every time you want to use the new clusto code, you’ll need to do this:

    $ cd clusto
    $ source env/bin/activate
    $ export CLUSTODSN="sqlite:////path/to/sqlite.db"

I usually edit the activate script and add the export command somewhere near the top.
