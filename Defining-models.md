**Note:** If you're defining your own models, you also need to update the [collection configuration](Configuring-the-collection).

***

The models can be defined by extending the [`Model`](Model) class. When extending the [`Model`](Model) class, the minimal thing you should do is to define a unique [`type`](Model#static-type) (can be either a number or a string):

```javascript
import {Model} from 'mobx-collection-store';

class Person extends Model {}
Person.type = 'person';
```

Other things that can be defined that are specific to the library are [References](References) with the [`refs`](Model#static-refs) property, and default values with the [`defaults`](Model#static-defaults) property:

```javascript
class Pet extends Model {}
Pet.type = 'pet';
Pet.refs = {owner: 'person'};
Pet.defaults = {
  age: 0,
};
```

In order to ensure some properties are always observables, no matter what is given in the constructor, you should define those properties in [`defaults`](Model#static-defaults). It is enough to set them to `null`.

If you're using TypeScript, you can define the model in the following way:

```typescript
class Pet extends Model {
  static type = 'pet';
  static refs = {owner: 'person'};
  static defaults = {age: 0};
}
```