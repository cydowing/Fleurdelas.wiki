### Graphic Methods

These methods allow the vizualisation of the data


##### 3D data viewer

```idl
; Initialization of the object
dum = lasObj.view()
```

##### Some examples
***

Initialize the fleurdelas class object
```idl
lasobj = fleurdelas()
```
Link the LAS file to the object
```idl
root = File_dirname(File_dirname(Routine_filepath('fleurdelas__define')))
inputFile = Filepath('MiltonKeynes.las', ROOT_DIR=root, SUBDIRECTORY=['data'])
lasobj.loadDataWithPath, inputFile = inputFile
```

Load data into object/'s data member. 
```idl
dum = lasobj.getData(/ALL)
```

Display the data
```idl
dum = lasobj.view()
```
