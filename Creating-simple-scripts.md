# Overview
While there's a way for you to leverage powerful commands in clusto, sometimes that is a bit overkill or it just doesn't tie neatly into your workflow. Sometimes you just want to write a quick and easy one-off script to load your data into clusto and will probably never use it again, so implementing a command would take too much time.

If you wanna get cranking really fast follow these simple steps:

## Mini guide to writing a clusto-aware script

1. Import clusto and script_helper, like this:
    ```python
    import clusto
    from clusto import script_helper
    ```
2. Load the configuration file and connect to the clusto database, you can specify whatever config file you want:
    ```python
    conf = script_helper.load_config('/etc/clusto/clusto.conf')
    clusto.connect(conf)
    ```
3. At this point, you are all set and can use clusto methods to do stuff:
    ```python
    print clusto.get_entities(clusto_types=['pool'])
    p = clusto.get_by_name('some_pool')
    for i in p.contents():
        print i.name
    ```

That's it!