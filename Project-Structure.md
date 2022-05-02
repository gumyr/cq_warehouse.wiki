# Directory Structure
The main directory structure is as follows:
* /docs
* /examples
* /scripts
* /src/cq_warehouse
* /tests

## docs
The documentation is located at https://cq-warehouse.readthedocs.io/en/latest/index.html and is largely auto generated from the cq_warehouse source code. All source code should follow the google python style guide which enables the sphinx documentation system to build documentation directly from the comments in the code.

Extensions to the CadQuery classes present a difficulty to the sphinx system as normally classes are defined in a single module, while extensions monkey patches many new (and some existing) CadQuery methods. To cope with this complication, there is a `build_extensions_doc.py` script (in the scripts directory) that builds a version of `extensions.py` suitable for sphinx. This allows the auto-generated extensions documentation to look a though it was part of CadQuery documentation itself.

## examples
To aid with understanding how new cq_warehouse features are used there are many examples in this directory. 

## scripts
Project scripts should be located here. Current there are two:
* `build_extensions_doc.py` described above, and
* `build_cadquery_patch.py` which creates a patch to CadQuery adding cq_warehouse extensions.

## src/cq_warehouse
All of the source code for cq_warehouse is located here.