## Set up EasyBuild environment:

At CSCS EasyBuild can be used through the module `EasyBuild-custom`. This modules defines the location of the EasyBuild program, configuration files, recipes and installation directories. The CSCS module also depends on the CPU architecture on CSCS-installed CRAY systems. Therefore the correct software stack has to be loaded in order to allow `EasyBuild-custom` to be used. For example to access the *gpu* software stack (haswell-based) on daint
```
$ module load daint-gpu EasyBuild-custom
```
and to access the *mc* (multicore) software stack (broadwell-based) on daint
```
$ module load daint-mc EasyBuild-custom
```

By default the EasyBuild software and modules on CSCS-installed CRAY will be installed at 
```
$HOME/easybuild/<system-name>/${CRAY_CPU_TARGET}
``` 
and for non-CRAY systems
```
$HOME/easybuild/<system-name>
``` 
where `<system-name>` is the name of the cluster, e. g., `daint`, `brisi`.

## External variable dependencies:

The `EasyBuild-custom` module depends on two environment variables `EASYBUILD_PREFIX` and `EB_CUSTOM_REPOSITORY`. The former defines the installation folder `EASYBUILD_INSTALLPATH` variable. And the later defines the CSCS EasyBuild repository folder. This is automatically set to the last CSCS repository version.

The variable `EB_CUSTOM_REPOSITORY` is unset when the `EasyBuild-custom` module is unloaded. 

## Changing the default installation folder and Easybuild repository:

* You can override the default installation folder by setting the `EASYBUILD_PREFIX` variable before loading  the `EasyBuild-custom` module
````
$ export EASYBUILD_PREFIX=/your/preferred/installation/folder
$ module load `EasyBuild-custom`
```
* You can override the default CSCS repository folder by setting the `EB_CUSTOM_REPOSITORY` variable before loading the `EasyBuild-custom` module
````
$ export EB_CUSTOM_REPOSITORY=/your/cscs/repository/folder
$ module load `EasyBuild-custom`
```

## Building a program
```
$ eb Program-xxxxxxx.eb -r
```

## Using the new modules on a clean shell

* You need to load the `EasyBuild-custom` module before using your own modules
```
$ module load EasyBuild-custom
$ module load ProgramModuleName/version
```
Note that *ALL* previous section apply to this stage. Therefore any change to the `EASYBUILD_PREFIX` variable should be performed before loading the `EasyBuild-custom` module.

```
$ export EASYBUILD_PREFIX=/your/preferred/installation/folder (if set when the desired software was installed)
$ module load EasyBuild-custom
$ module load ProgramModuleName/version
``` 
Alternatively, one can use just the easy-built program module directly
```
$ module use /your/easybuild_installpath/installation/folder/modules/all
$ module load ProgramModuleName/version
```

## Sharing modules with your group

* By default the `EASYBUILD_PREFIX` is set to a folder inside your $HOME. But the $HOME folder is not readable by other users. Therefore you need to allow read-only access to others
```
$ chmod g+rx $HOME
```
or you need to change the `EASYBUILD_PREFIX` variable to point to a folder inside $SCRATCH and re-compile the software.