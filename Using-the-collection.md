# Initialisation

The collection can be initialised without any parameters, or it can receive a previously serialised collection. To serialise a collection, the [`toJS`](Collection#toJS) method should be used:

```javascript
const collectionA = new Collection();
collectionA.add({firstName: 'John', 'person');
const data = collectionA.toJS();

const collectionB = new Collection(data);
console.log(collectionB.length); // 1
```

# Adding models
Models can be added to a collection in four ways:
1. As an existing model instance: `collection.add(modelInstance);`
2. As an array of existing model instances: `collection.add([modelInstanceA, modelInstanceB]);`
3. As an plain object and a model type: `collection.add(plainObject, modelType);`
4. As an array of plain objects and a model type: `collection.add([plainObjectA, plainObjectB], modelType);`

The returned value will be a model instance or an array of model instances.

**Note:** When adding an array of plain JS objects, all of them need to be of the same type.

# Finding models
## Find all models of a certain type
This can be done in two ways:

```javascript
// The collection will expose properties that have same names as the registered model types.
console.log(collection.person); // An array of models

console.log(collection.findAll('person')); // An array of models
```

## Finding an exact model

```javascript
console.log(collection.find('person', 1));
```

## Finding a first model of a certain type

```javascript
console.log(collection.find('person'));
```

**Note:** If there are multiple models, it will most likely return the one that was added first, but the order is not guaranteed.

# Removing models

```javascript
// Removing an exact model
collection.remove('person', 1);

// Remove all models of a certain type
collection.removeAll('person');

// Empty the collection
collection.reset();
```

# Updating models

Existing properties on models can be updated with normal property assignments. There are also three methods that can be used: [`assign`](Model#assign), [`assignRef`](Model#assignref) and [`update`](Model#update):

```javascript
const john = collection.add({firstName: 'John', lastName: 'Doe'}, 'person');
const jane = collection.add({firstName: 'Jane', lastName: 'Doe'}, 'person');

// Should be used only for existing properties
john.lastName = 'Smith';

// Can be used for existing and new properties
john.assign('age', 42);

// Assign a dynamic reference to a model
john.assignRef('spouse', jane);

// Update multiple values
john.update({lastName: 'Williams', age: 25, spouse: null, city: 'San Francisco'});
```

**Note:** Direct assignment should not be used for new properties because the added property won't be observable (this is a MobX limitation).

***

For specifics about the exact parameters that can be used with the mentioned methods, check out the [Collection API reference](Collection).