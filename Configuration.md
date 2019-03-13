# Concepts
The main goal of AnyCollect configuration is to separate the static configuration (extensions, queries) from dynamic mutual state (env variables, targets) to simplify deployment to many-host cluster environments. There are some cool features to do so such as:
* Service Discovery: integration with KV storages (consul, etc) to provide dynamic list of targets to be monitored
* Environment variables: use of environment variables to provide host specific properties

# Format
AnyCollect configuration is a set of yaml config files. Every file contains a set of extensions to be loaded by extension system. 
Every extension definition has to start with `!load` tag.
```yaml
extensions:
- !load
  extension: ...
  instance: ...
- !load
  extension: ...
  instance: ...
```

# Extension Definition
Every AnyCollect extension may have the following attributes:
* `extension` -  name of extension (i.e. JmxReader, Slf4jWriter, SocketWriter)
* `instance` - name of instance (i.e. jmx, slf4j, graphite) - this name is to use this instance as a dependency for next extension instances
* `scope` - **`local`** | `global`
* `injectMode` - **`manual`** | `auto`
* `priority` - **`default`** | `override`
* `dependencies` - list of dependencies to be injected into the current extension instance
* `config` - an extension may have own specific properties to be specified here
```yaml
extension: <extensionName>
instance: <instanceName> | default <extensionName>
scope: <scope> | default local
injectMode: <injectMode> | default manual
priority: <priority> | default default
dependencies:
  <dependencyName>: !ref <instanceName>
config:
  <key>: <value>
  ...
```

## Scope
* local - the instance cannot be referenced in other configuration files
* global - the instance can be referenced in other configuration files
## InjectMode
* manual - `<dependencyName> !ref <dependencyName>` must be always used to inject this extension instance
* auto - if no dependency specified, this instance can be injected automatically (see next section)
## Priority
In case of use auto injection mechanism (when `<dependencyName> !ref <instanceName>` is not explicitly specified) the suitable instance with the highest priority is injected.
* default - weak priority, used to define default instance that can be overridden
* override - strong priority, cannot be overridden

## Dependencies
When you need to define a single dependency for extension instance you should do it using tag `!ref`. If you need to pass a list of dependencies, use `!refs` tag.
```yaml
extensions:
- !load
  extensions: Sample
  instance: sample
  dependencies:
    single: !ref <instanceName>
    list: !refs
    - <instanceName>
    - <instanceNam>
```

Example:
```yaml
extensions:
- !load
  extension: GraphiteTagSerializer
  instance: graphiteSerializer
  scope: local # we don't want to export this instance to global scope
  injectMode: manual # we don't want this instance to be automatically injected
  # there is no dependencies for this extension
  # this serializer doesn't need config

- !load
  extension: SocketWriter
  instance: graphite
  scope: global
  injectMode: manual
  dependencies:
    serializer: !ref graphiteSerializer # SocketWriter needs to know how to serialize Metric to String
  config: # socket specific config
    host: localhost
    port: 2003
    protocol: TCP
```

# Variable substitution
AnyCollect extension system provide a clear way to use variables in configuration. For now only environment variables is used to substitute, but other ways (Vault, env files) may be implemented in future. `!var` tag is used to do this. The previous example may be overwritten using `!var`:
```yaml
extensions:
- !load
  extension: GraphiteTagSerializer
  instance: graphiteSerializer
  scope: local
  injectMode: manual

- !load
  extension: SocketWriter
  instance: graphite
  scope: global
  injectMode: manual
  dependencies:
    serializer: !ref graphiteSerializer
  config: 
    host: !var GRAPHITE_HOST # variable substitution
    port: !var GRAPHITE_PORT # variable substitution
    protocol: TCP
```