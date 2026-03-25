When an app is suited to run multiple jobs within a single VIP execution workflow, for instance through a combination of input parameters with multiple values, special attention should be paid to the naming of output files. This is defined by the `"path-template"` field in the boutiques descriptors `"outputs"` section.

Assuming each job produces one output file, then the output file name must be constructed in `"path-template"` in a such way that:
- each job produces a unique output filename for a given combination of inputs. If two different jobs within a single execution workflow have the same output filename, then the second job that runs will overwrite the result of the first job, which is generally not the desired behaviour.
- the total number of jobs that get executed must exactly match the number of output filename combinations. It typically means that it's not possible to give full control of the output filename to end users : settings such as `"path-template": "[OUTNAME]"` should then be avoided, in favor of some more "mechanical" naming.

One way to achieve this is to build `"path-template"` as a combination of all input parameters that can take multiple independent values within a single execution workflow. The base name of an input file can be reused as a part of the output name, with some extra prefix and/or extensions stripping. For instance:
```
    "path-template": "output_[INPUT_FILE]_[PARAM1]_[PARAM2].out",
    "path-template-stripped-extensions": [".in"],
```
This parameter also supports uploading outputs from sub-directories : 
```
    "path-template":"subdir/res_[NAME].txt"
```

Using `"path-template"`, it is also possible to select folders as `"output-files"`, in which case all of the files under this folder (including sub-folders) will be uploaded. 
In order to do this, the `"path-template"` parameter must be specified with the name of the folder to upload as value : 
```
    "path-template":"folderName"
```
As of now this functionality only works for local and girder executions. 
Be aware that if the folder or files with the same name already exist at the chosen path, VIP will fail and return an error with local execution.


VIP client API supports multiple `"output_dir"`, which are added in the `"resultsLocation"` array in REST API JSON.
This allows results to be dispatched in different folders when using dot product.