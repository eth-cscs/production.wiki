# UES standard ways to refer to certain dependencies in build recipes

## CUDA dependencies

The standard way to address CUDA builds is to add the module `cudatoolkit/...` in `builddependencies` as below:
```
    version = ...
    cudaversion = 9.1
    versionsuffix = '-cuda-%s' % cudaversion

    ...
    builddependencies=[
        ...
        ('cudatoolkit', '%s.85_3.18-6.0.7.0_5.1__g2eb7c52' % cudaversion, EXTERNAL_MODULE),
    ]
```

Sometimes additional environment variables might be required, e. g. `CRAY_ACCEL_TARGET`, `CRAY_TCMALLOC_MEMFS_FORCE`, ... 
In order to set all options and paths required by builds for Pascal GPUs (nvidia60), the following dependency 
might be used:
```
    dependencies = [
        ...
        ('craype-accel-nvidia60', EXTERNAL_MODULE),
    ]
```
Please note that you might get performance issues in some cases using this dependency, so use it only after testing it carefully. 
As a matter of fact, during the build a specific version of `cudatoolkit` will be used, whereas at runtime the _craype-accel-nvidia60_ dependency will load the __default__ versions of the following modules:
* `craype-accel-nvidia60`
* `cray-libsci_acc`
* `cudatoolkit`

For minor changes, e. g. when a new revision of the same cudaversion is installed, this should work in most of the cases. Should you absolutely require a specific version of _cudatoolkit_, please change the 'cudatoolkit/...' entry from `builddependencies -> dependencies`, as shown in the following example:

```
    version = ...
    cudaversion = 9.1
    versionsuffix = '-cuda-%s' % cudaversion

    ...
    dependencies=[
        ...
        ('craype-accel-nvidia60', EXTERNAL_MODULE),
        ('cudatoolkit', '%s.85_3.18-6.0.7.0_5.1__g2eb7c52' % cudaversion, EXTERNAL_MODULE),
    ]
```
__NB__: This will fail if the specific _cudatoolkit_ module is not available on the system anymore.

## Python

Cray provides separate modules for Python 2 and 3. In order to facilitate future version updates it was decided that Python should be referenced as follows in EasyBuild recipes:

```
    py_maj_ver = '3'
    py_min_ver = '6'
    py_rev_ver = '1.1'

    pyshortver = "%s.%s" % (py_maj_ver, py_min_ver)
    pyver      = "%s.%s.%s" % (py_maj_ver, py_min_ver, py_rev_ver)
```

`pyver` and `pyshortver` are conform to EasyBuild (see [easyconfig templates](https://easybuild.readthedocs.io/en/latest/version-specific/easyconfig_templates.html)).