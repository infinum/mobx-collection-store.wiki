# mobx-collection-store

Structured data store for MobX. Partially influenced by [Backbone Collections](http://backbonejs.org/#Collection).

**Using [JSON API](http://jsonapi.org/)?** Check out [mobx-jsonapi-store](https://github.com/infinum/mobx-jsonapi-store) - All mobx-collection-store features, and JSON API helpers in one place.

***

[![Build Status](https://travis-ci.org/infinum/mobx-collection-store.svg?branch=master)](https://travis-ci.org/infinum/mobx-collection-store)
[![Test Coverage](https://codeclimate.com/github/infinum/mobx-collection-store/badges/coverage.svg)](https://codeclimate.com/github/infinum/mobx-collection-store/coverage)
[![npm version](https://badge.fury.io/js/mobx-collection-store.svg)](https://badge.fury.io/js/mobx-collection-store)

[![Dependency Status](https://david-dm.org/infinum/mobx-collection-store.svg)](https://david-dm.org/infinum/mobx-collection-store)
[![devDependency Status](https://david-dm.org/infinum/mobx-collection-store/dev-status.svg)](https://david-dm.org/infinum/mobx-collection-store#info=devDependencies)
[![Greenkeeper badge](https://badges.greenkeeper.io/infinum/mobx-collection-store.svg)](https://greenkeeper.io/)

## Basic usage

```javascript
import {Collection} from 'mobx-collection-store';

const collection = new Collection();

const john = collection.add({
  id: 1,
  firstName: 'John',
  lastName: 'Doe'
});

const jane = collection.add({
  id: 2,
  firstName: 'Jane',
  lastName: 'Doe'
});

console.log(collection.length); // 2

john.lastName = 'Williams';
console.log(john.lastName); // 'Williams'
```

For more advanced use-cases, check out the [getting started](Getting-started) guide, or the [examples](https://github.com/infinum/mobx-collection-store/tree/master/examples) folder.

## Getting started

The main idea behind the library is to have one instance of the collection that contains multiple model types. This way, there can be references between models that can handle all use cases, including circular dependencies.

* [Installation](Installation)
* [Defining models](Defining-models)
* [References](References)
* [Configuring the collection](Configuring-the-collection)
* [Using the collection](Using-the-collection)
* [Persisting data locally](Persisting-data-locally)
* [Redux DevTools](Redux-DevTools)

## API reference

The library contains the following elements:

* [Collection](Collection)
* [Model](Model)
* [TypeScript interfaces](Interfaces)

## License

The [MIT License](https://github.com/infinum/mobx-collection-store/blob/master/LICENSE)

## Credits

mobx-collection-store is maintained and sponsored by
[Infinum](http://www.infinum.co).

<img src="https://infinum.co/infinum.png" width="264">