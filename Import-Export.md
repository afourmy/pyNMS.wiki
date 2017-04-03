For both import and export, NetDim relies entirely on Excel format. 
Two python libraries are used:
  * xlrd to read the excel file at import
  * xlwt to create the excel file at export

# Import of objects in NetDim

The following rules are used at import:
  * to import objects of a given subtype, the imported excel file must have a sheet named by the subtype
  * each row defines an object, each column defines a property
  * any property can be imported, even if it doesn't natively exist in NetDim's model. A property that does not exist is automatically added to the model.
  * native properties do not necessarily need to be imported: if they're not in the file, they will be initialized to a default value.
  * some properties are mandatory to create the object:
    * a link is defined with a source node and a destination.
    * an interface is defined with a node and a link.