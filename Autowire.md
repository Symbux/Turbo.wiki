The autowire module is a simple way to automatically register and intialise
your controllers, services, tasks, fibres, etc.

The autowire module has a series of built-in folders that it will scan on
bootup (if enabled) and will attempt to import, register and initialise them,
currently plugins must be registered manually due to the differences in the
way they are handled.

By default autowire will look at the `src/` folder in your project and then
scan them folders with the defined folder list, if you need a different base
path, then see the `Custom base path` section.

To enable autowiring, simply define `autowire: true` in your engine config,
see below:

```typescript
import { Engine } from '@symbux/turbo';

const engine = new Engine({
	autowire: true,
	...
});
```

<br>

## Pre-defined folders

Below are the pre-defined folders that the autowire module will look at:

* fibre / fibres
* controller / controllers
* provider / providers
* task / tasks
* service / services

<br>

## Custom base path

By default, the autowire module will check the folders, in the `src/` directory,
if you need a different path, then you can pass a different base path, to do this,
simply define the `basepath` field in the engine config, like so:

```typescript
import { Engine } from '@symbux/turbo';
import { resolve } from 'path';

const engine = new Engine({
	autowire: true,
	basepath: resolve('./demo'),
	...
});
```

<br>

## Adding your own folders

Of course, you may want to use your own folders, that's fine! To do so, you
simply need to add them to the `folders` property of your engine config:

> Folders should be relative to the `src/` (or overridden `basepath`) directory.

```typescript
import { Engine } from '@symbux/turbo';

const engine = new Engine({
	autowire: true,
	folders: [
		'path/to/my/folder',
		'path/to/another/folder',
	],
	...
});
```
