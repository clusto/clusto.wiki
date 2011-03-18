Clusto keeps a history of every change you make.  It is possible to look back in time and see the state of Clusto at any point in the past.  Clusto keeps track of a global "working version", which is a number that is incremented every time data is changed in the Clusto database, such as creating and deleting Entities, adding, modifying, or deleting Attributes, etc.

Here's an example:

```pycon
>>> start_version = clusto.get_latest_version_number()

>>> start_version
1012L

>>> server = PenguinServer("LexServer3")

>>> server.entity.version
1013L

>>> clusto.get_latest_version_number()
1013L
```

First, we ran <tt>clusto.get_latest_version_number()</tt>.  This retrieves the version number assigned to the last modification made to the Clusto database.  The next modification will always be given a version number one higher than this value.  We verified this by creating a new PenguinServer and examining its version number.  The version number is a special property of the underlying Entity, so it is not exposed directly by the PenguinServer Driver.  To examine it, we have to look to the underlying Entity by checking <tt>server.entity.version</tt>.

So far so good.  Now, let's do some time travelling.  Let's go back to the time before LexServer3 existed, and see what happens if we look for it:

```pycon
>>> clusto.get_by_name("LexServer3")
PenguinServer(name=LexServer3, type=server, driver=penguinserver)

>>> clusto.SESSION.clusto_version = start_version

>>> clusto.SESSION.clusto_version
1012L

>>> clusto.get_by_name("LexServer3")
LookupError: LexServer3 does not exist.
```

By setting clusto.SESSION.clusto_version to a previous version number, we transported ourselves back in time to the version before LexServer3 existed.  Then we tried to look it up, and we got an error because, at the version we specified, LexServer3 did not yet exist.

Now let's go back to the present:

```pycon
>>> clusto.SESSION.clusto_version = clusto.working_version()

>>> clusto.get_by_name("LexServer3")
PenguinServer(name=LexServer3, type=server, driver=penguinserver)
```

Any changes you make through Drivers will be stored in this versioning system, too.  You'll always be able to go back in time and examine the state of the system at any particular point in time.

Lex TODO:

* transactions
* setting description and user for commits
* document future feature possibility: see what changed in a given version
