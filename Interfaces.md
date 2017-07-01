# IType
All possible types of the model id. This is a private interface and is not exposed outside of the library.

# ICollection
[Collection](Collection) interface

# IModelConstructor
Interface for the [Model](Model) constructor

# IModel
Interface for the [Model](Model) instance

# IDictionary
Basic key/value interface. This is a private interface and is not exposed outside of the library.

# IReferences
Interface for the [`refs`]([Model#static-refs]) definition.

# IExternalRef
Interface for the [Indirect reference](References#indirect-references). This is a private interface and is not exposed outside of the library.

# IPatch
Interface exposed in the patch related functions. It is an object based on the [JSON Patch](http://jsonpatch.com/) specification, with an additional `oldValue` property. The `op` values are exposed as a `patchType` enum.