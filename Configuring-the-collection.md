The default collection should be extended in case we want to use [custom models](Defining-models). In this case, we need to define a [`types`](Collection#static-types) property on the extended class that contains a list of all defined models:

```javascript
class MyCollection extends Collection {}
MyCollection.types = [Person, Pet];

const collection = new MyCollection();
```