The UI plugin is quite an important package that will come out soon that extends the
functionality of the core Turbo engine with support for a server-side rendered UI. This
UI is specifically designed to be used as a back office/admin system for managing UI-compatible
plugins, but later on, we plan to offer full frontend rendering and a built-in page builder
for creating user-facing interfaces.

The UiPlugin will use the [Vue.js v3](https://v3.vuejs.org/) framework and under the
hood will use the [Vite](https://vitejs.dev/) build system to compile and render the
interface.

The UiPlugin will provide various functional packages and hooks for creating and managing
your own views, alongside allowing plugins to register their own views and offering
form builders and general UI management.

## Features

* Powered by [Vue.js v3](https://v3.vuejs.org/).
* Built with [Vite](https://vitejs.dev/).
* View registration and customised routing.
* Form builder for creating quick forms.
* Theme system for customising the look and feel of the UI (inc. light/dark modes).
* Page builder for creating user-facing interfaces (future).
* Built-in authentication system for managing users.
* Built-in permission system for managing user permissions.
* Built-in user management system for managing users.
* Built-in user group management system for managing user groups.
* Exposed API for plugins to register their own views.

> This project is yet to start development.
