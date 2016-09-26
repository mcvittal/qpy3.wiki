# Qpy wiki

This wiki will provide code samples and documentation on all processing functions available in the Qpy project to help you get started with writing standalone QGIS python scripts. 

## Getting started with qpy

### Ensuring that qpy is in your system path

If this project was not installed via pip, and is not sitting somewhere in your path, or you just want to be sure your script will execute, add the following lines to your python script at the top:

    import sys
    sys.path.append("/path/to/qpy/project/folder")


### Linux

Start a python2 shell either in the base directory of this Github project or have this module in your system path. Then simply import qpy. 

    $ python2  
    Python 2.7.12+ (default, Sep  1 2016, 20:27:38)  
    [GCC 6.2.0 20160822] on linux2  
    Type "help", "copyright", "credits" or "license" for more information.  
    >>> import qpy  
    Initializing qpy for a linux system
    >>> 

Running your standalone script would be as simple as doing the following:  

    $ python2 my_qpy_script.py

Or, if you have your shebang set up properly:

    $ ./my_qpy_script.py

### Windows

Currently a nice fully standalone solution like in Linux has not yet been found. Instead, your standalone script must be called within an instance of QGIS from the python console like this:

    >>> import os; os.chdir(r"C:\path\to\script\folder"); execfile("my_qpy_script.py")

### OSX

OSX is currently not supported due to not having access to Apple products. Feel free to test and submit a pull request.




