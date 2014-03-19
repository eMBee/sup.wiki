With the sup release 0.14 some major changes require some migration (and cautionary steps). First of all, if you haven't already done it: backup your index and preferable the whole .sup directory. To be able to use sup 0.14 you need to run Ruby 1.9 (Ruby 2.0.0 is still broken because of RMail).

1. Use [sup-dump](https://github.com/sup-heliotrope/sup/wiki/Backing-up-the-index) to back up the index.
2. Back up your ~/.sup directory (with config files and index)
3. Upgrade sup

## Migration
Sup 0.14 uses Psych for storing YAML documents (the format of Sup's configuration files), after upgrading to Sup 0.14 use the migration utility 

> _Note:_ As of sup later than 0.15.4 and commit 7cc4663 ([#268](https://github.com/sup-heliotrope/sup/pull/268)) migrating old YAML documents are no longer supported for rubies > 2.1, the migration script will be deprecated completely in the future. If you do not manually migrate your config files you could try to downgrade ruby to <= 2.0 and run the migration utility.

1. ```sup-psych-ify-config-files``` 

to update the format of the ```.sup/sources.yaml``` file. If something goes wrong, you probably need to manually re-add the sources (make sure that the source IDs match the old configuration!).

That's it!