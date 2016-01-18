I have had trouble getting the virtual env to correctly find the dynamic library (liblikelihood.so/dylib)

When using virtualenv-wrapper there is a number of postactivate/postdeactivate and so on scripts that we can make set the LD_LIBRARY_PATH and remove it again. (DYLD_LIBRARY_PATH on OSX) 

Something like the following should work. 

In postactivate to set DYLD_LIBRARY_PATH
```bash
export _OLD_DYLD_LIBRARY_PATH="$DYLD_LIBRARY_PATH"
export DYLD_LIBRARY_PATH="$VIRTUAL_ENV/lib:$DYLD_LIBRARY_PATH"
```

In postdeactivate to remove the setting again
```bash
if ! [ -z ${_OLD_DYLD_LIBRARY_PATH+x} ] ; then
    DYLD_LIBRARY_PATH="$_OLD_DYLD_LIBRARY_PATH"
    export DYLD_LIBRARY_PATH
    unset _OLD_DYLD_LIBRARY_PATH
fi
```