The HTTP plugin is a built-in plugin that comes with a full flow for
building HTTP services. The plugin is built on top of Express, and
provides a simple solution for building powerful APIs with little effort.

The HTTP service comes with a HTTP service, decorators, interfaces and
types, middleware and more. You can find an example of it's usage through
this [guide](Controllers) about controllers.

<br>

## Features

* A service for the express web server.
* Multiple method decorators for routes, like GET, POST, PUT, DELETE, etc.
* A middleware interface for authentication.
* Context and response objects for accessing request/response data.

<br>

## Usage

Below is an example of setting up the http plugin with the engine.

```typescript
import { Engine, HttpPlugin } from '@symbux/turbo';

const engine = new Engine({
	autowire: true,
});

engine.use(new HttpPlugin({
	port: 80,
}));
```

<br>

## Options

Available options below.

| Name | Type | Default | Description | Required |
| --- | --- | --- | --- | --- |
| `port` | `number` | `null` | The port to listen on. | ✅ |
| `host` | `string` | `null` | The host to listen on. | ❎ |
| `static` | `Array<IOptionsStaticItem>` | `[]` | ❎ |
| `cache` | `ICache` | `undefined` | A cache library that implements `Http.ICache`. | ❎ |
| `uploads.enabled` | `boolean` | `false` | Whether to enable automatic file upload. | ❎ |
| `uploads.maxFileSize` | `number` | `52428800` (50MB) | Max file upload size. | ❎ |
| `uploads.tempFileDir` | `string` | `/tmp` | The location of uploaded files. | ❎ |
| `uploads.debug` | `boolean` | `false` | Outputs debug information from the plugin for the upload middleware. | ❎ |
| `uploads.uploadTimeout` | `number` | `undefined` | Timeout for uploading. | ❎ |
| `security.trustProxy` | `Array<string>` | `undefined` | Array of trusted proxies. | ❎ |
| `security.disablePoweredBy` | `boolean` | `true` | Disables the "powered-by" header. | ❎ |
| `security.enableHelmet` | `boolean` | `false` | Enables the [Helmet](https://www.npmjs.com/package/helmet) security middleware for express. | ❎ |
| `security.helmetOptions` | `Record<string, any>` | `undefined` | Any options for helmet to be forwarded to the express plugin. | ❎ |