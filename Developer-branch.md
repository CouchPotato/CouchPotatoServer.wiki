I've been working on a NoSQL version for CP a while now and it's ready to test on a bigger scale, but I need your help! **The develop branch is currently 375 commits ahead of the master.**
Almost everything was saved to SQLite which cause locked tables and other weird issues on slower system, the move to the new system should prevent this. But also should make adding new stuff easier.

**If anything is unclear on this page, please let me know**

***

### What you can do to help
Before I merge it on the master I need to test on other peoples systems. What needs to be tested, you ask? **EVERYTHING**! If you can help me out, just use CP like you normally would, don't disabled anything, use the renamer, add movies etc.
Be aware that if there are big bugs, you might need to do this again from the beginning. Meaning a start from the backup-ed database, losing the movies added after the nosql test.

Before you can start you need to do a few things:

1. Use a git install. 
2. Know git and terminal well enough to pull from a different branch
3. **Backup you data folder**. I'm not saying everything will be lost, but you know, it could. So better be safe.
4. Shutdown CP
5. Checkout the `develop` branch with `git fetch origin` + `git checkout -b develop origin/develop`
6. Remove leftover .pyc files `find your/path/to/ -name "*.pyc" -exec rm -rf {} \;` (This is normally done by the updater, which we don't use to update now ;))
7. Start CP like you normally would, it will start migrate
8. Please [post the migration times here](https://github.com/RuudBurger/CouchPotatoServer/issues/3255)
9. Check if all your wanted and managed movies are still there
10. Check if ignored/seeding/downloaded release are still listed
11. Check if you categories, profiles and quality sizes (if you changed them) are still correct in settings

***

### Reporting bugs
This test isn't really useful if the bugs found aren't reported ;)

1. [Follow these guidelines when posting](https://github.com/RuudBurger/CouchPotatoServer/blob/develop/contributing.md)
2. Get a big (mental) hug for helping me out

***

### Developers using the API in their apps
There are some small changes in the API. Please test out your app and change where needed. If anything is unclear, please let me know via ISSUEs. Make sure to tag the issue with [API], I'm happy to help.

### Using the normal branch again

1. Shutdown CP
2. Rename the `couchpotato.db.old` to `couchpotato.db` in your data folder. Or use the backup you've made in step 3 above.
3. Get back normal branch by doing a `git checkout master`
4. Remove the "database" folder inside the CP data folder.
5. Start CP