# @magic/entities

exports most html entities.

[![NPM version][npm-image]][npm-url]

[npm-image]: https://img.shields.io/npm/v/@magic/entities.svg
[npm-url]: https://www.npmjs.com/package/@magic/entities

## installation:

```bash
  npm install @magic/entities
```

## usage:

### import entities

@magic/entities export an array of entities.

each entity is an array of the form [numId, symbol, stringId, info]

```javascript
import { entities } from '@magic/entities'

// entities is an array filled with arrays:

const item = entities[4]
const [numId, symbol, stringId, info] = item

// not all entities have a stringId or a symbol.
```

### isEntity

isEntity can test if a string is a valid entity.

isEntity also tests if the string exists in the entities list.

```javascript
import { isEntity } from '@magic/entities'

isEntity('&#39;') // true
isEntity(39) // false
```

### entityFromId

entityFromId can be passed a string or number.

wraps string in & and ;

wraps numbers in &# and ;

```javascript
import { entityFromId } from '@magic/entities'

entityFromId(39) // '&#39;'
entityFromId('lt') // '&#lt;'
```

#### changelog

##### 0.0.1

first commit

##### 0.0.2

add quot for quotation marks. #quot; is a thing...

##### 0.0.3

bump required node version to 14.2.0

##### 0.0.4

update @magic/types

##### 0.0.5

- bump required node version to 14.15.4
- update dependencies

##### 0.0.6

update dependencies
update @magic/test devdependency

##### 0.0.7

update dependencies

##### 0.0.8

update dependencies

##### 0.0.9

update dependencies

##### 0.0.10

update dependencies

##### 0.0.11

update dependencies

##### 0.0.12

update dependencies

##### 0.0.13

- update dependencies

##### 0.0.14

- update dependencies
- add typescript and jsdoc types

##### 0.0.15

- update dependencies

##### 0.0.16

- update tsconfig for typescript 6.0.x
- update dependencies

##### 0.0.17

- fix main field in package.json

##### 0.0.18

- update dependencies

##### 0.0.19

- add types exports
- add npm run tsc, tsc:test, lint and check tasks
- add @magic/lint
- update dependencies

##### 0.0.20

- update dependencies

##### 0.0.21

- update dependencies

##### 0.0.22 - unreleased

...
