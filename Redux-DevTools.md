Starting with version 1.4.1, mobx-collection-store can work together with [Redux DevTools Extension](https://github.com/zalmoxisus/redux-devtools-extension).

Everything that's required to make them work together is [mobx-store-devtools](https://github.com/infinum/mobx-store-devtools):

## Installation

```bash
npm install --save-dev mobx-store-devtools
```

## Setup

```javascript
import {init} from 'mobx-store-devtools';
import {Collection} from 'mobx-collection-store';

const collection = new Collection();
init(collection); // This can be any instance of the collection or jsonapi store
```