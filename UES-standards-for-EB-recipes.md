# UES standard ways to refer to certain dependencies in build recipes

## CUDA dependencies

In order to set options and paths required by builds for Pacal GPUs (nvidia60), the following dependency should be used instead of solely putting `cudatoolkit/...`:

```
    dependencies = [
        ...
        ('craype-accel-nvidia60', EXTERNAL_MODULE),
    ]
```

This will load the ****default**** versions of the following modules, which are currently available on the system:

* craype-accel-nvidia60
* cray-libsci_acc
* cudatoolkit

Should you require a specific version of cudatoolkit, please add the subsequent lines to your recipe:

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

## Python

Cray provides separate modules for Python 2 and 3. In order to facilitate future version updates it was decided that Python should be referenced as follows in EB recipes:

```
    py_maj_ver = '3'
    py_min_ver = '6'
    py_rev_ver = '1.1'

    pyshortver = "%s.%s" % (py_maj_ver, py_min_ver)
    pyver      = "%s.%s.%s" % (py_maj_ver, py_min_ver, py_rev_ver)
```

`pyver` and `pyshortver` are conform to EasyBuild (see [easyconfig templates](https://easybuild.readthedocs.io/en/latest/version-specific/easyconfig_templates.html)).