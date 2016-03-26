# Goals

lively.modules provides a framework for loading, defining and interactively modifying *JavaScript modules*. A module is an entity containing JavaScript source code that adheres to the definition of the [ECMAScript Language Specification](https://tc39.github.io/ecma262/#sec-modules).

<small>For an intro to the topic see [ES6 In Depth: Modules at mozilla.org](https://hacks.mozilla.org/2015/08/es6-in-depth-modules/)</small>

Its main purpose is to

- Provide an interface to load modules and groups of modules (packages)
- Provide an interface to access and modify the runtime state of a module, i.e. its
    - dependencies (modules imported and modules that import it)
    - imported and exported values
    - source code
    - internal definitions
- Provide a user friendly and practical implementation of how imported modules are resolved <a name="resolve-module-note">*</a>.
- For the purpose of grouping modules together and providing a method for module lookup introduce a lightweight concept of a *package*.

<small><sup>[*](#resolve-module-note)</sup> The ES specification explicitly [leaves the semantics for "HostResolveImportedModule" open to module implementations](https://tc39.github.io/ecma262/#sec-hostresolveimportedmodule)</small>




 and to inspect and modify their runtime state (i.e. the source code and definitions of the module) and b) group modules into *packages*