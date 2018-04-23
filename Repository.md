The repo microservice provides a facade to communicate with Hadoop. All functions are supported to talk to Hadoop. Files and folder will be identified by the path.

## Location
We split the repository into two parts. The ``repo`` and the `` workflow``. The ``repo`` contains the files and data. And the ``workflow`` contains the saved workflows.

## Get the file structure
The REST interface of this microservice provides the method ``getHdfsStructure`` to get the whole file structure, including folders and files.