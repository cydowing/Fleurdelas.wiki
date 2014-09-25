### Graphic Methods

These methods allow the vizualisation of the data


##### fleurdelas::view() 

Display object's data member into a 3D data viewer

```idl
; Starting the 3D view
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

Load data into object's data member. 
```idl
dum = lasobj.getData(/ALL)
```

Display the data
```idl
dum = lasobj.view()
```

et voila !

![Fleurdelas::view](https://github.com/carbomap/Saints/blob/Zulu/img/fleurdelas_viewer.jpg)

