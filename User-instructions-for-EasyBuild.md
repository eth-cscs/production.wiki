## Set up EasyBuild environment:

```
module load EasyBuild-custom
```

The default prefix will under $HOME/_system-name_ (such as 'daint'). 

* You can override it by exporting:
````
export EASYBUILD_PREFIX=/your/prefix
```

## Building
```
$ eb Module-xxxxxxx.eb -r
```
## Using the new modules on a clean shell

* You can load the EasyBuild module or:

```
$ module use $HOME/easybuild/system/modules/all
$ module load Module/version
``` 

## Sharing modules with to your group

* By default your $HOME folder is not readable by other users
  * Therefore you need to allow read-only access to others:
```
$ chmod g+rx $HOME
```