
# Updating Version

Before doing a release, the code must be assigned a new version, committed to github and tagged in github repo.

First run **git tag** to find the latest version. Pick the next highest version number. The tags in github start with **v** because tags cannot start with numeric values.

**git tag example:**
```Bash
$ git tag
v3.1.1
```

Now update **VERSION** with a new version. Omit the **v** when setting the version in this file. 

**Ex:**
```Bash
$ echo "3.1.2" > VERSION
$ cat VERSION
3.1.2
```


Commit the above changes and push to **master:**

```Bash
git commit -m 'updated version...' VERSION
git push origin master
```

# Updating **HISTORY.rst**

Be sure to update and commit the **HISTORY.rst** file with changes in the code made since last release. 

### Tagging code

Now tag source with version:

```
git tag -a v3.1.2 -m 'Information describing release'
```

Don't worry if you screw up, you can commit more changes, push those changes and then perform **git tag** adding **-f** flag to change the tag (Warning: don't do this if you have pushed the tag which is the next step)

Push the tag to github:

```Bash
git push origin v3.1.2
```

# Documenting release on github

1. From https://github.com/nbcrrolls/txbr-source click on **releases** link.
1. Click on the **Draft a new release** button. 
1. In the **Tag version** field select the version set above.
1. Enter a release title and describe changes in release copying notes put into **HISTORY.rst**.
1. Click publish release.
