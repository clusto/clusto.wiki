Clusto stores versioning information for all objects. By default, all modifications to the clusto database are atomic. If you find yourself making a large number of related modifications at the same time, you may enclose them in a transaction so that the changeset is treated as a single version:

```python
try:
    clusto.begin_transaction()
    # make a bunch of changes to objects
    clusto.commit()
except:
    clusto.rollback_transaction()
```