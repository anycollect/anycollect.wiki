# Router
Router is the main extension in AnyCollect.
Router is responsible to transmit metrics from reader to processors and then to writers.

## Extension name:
`Router`

## Dependencies
`readers` - list of readers

`processors` - list of processors

`writers` - list of writers

## Config
Router's configuration is just a list of topology items.
Topology item contains `from`, `to` and `filters`
```yaml
config:
  topology:
  - from: jmx
    to: slf4j
    filters:
    - type: accept # All metrics from jmx reader is transmitted to slf4j writer
```
### Filters
* accept - accept all
```yaml
type: accept
```
* acceptKey - accept if all key predicates is true, otherwise neutral
```yaml
type: acceptKey
startsWith: <prefix> # optional
contains: <content> # optional
endsWith: <suffix> # optional
regexp: <regexp> # optional
```
* deny - deny all
```yaml
type: deny
```
* denyKey - deny if all key predicates is true, otherwise neutral
```yaml
type: denyKey
startsWith: <prefix> # optional
contains: <content> # optional
endsWith: <suffix> # optional
regexp: <regexp> # optional
```
### Chaining filters
Filters are applied in the order in which they are configured, so it is possible to stack deny/accept filters to achieve more complex rules.

If filter returns `accept`, next filters is not even checked, metric is **accepted** by chain.

If filter returns `deny`, next filters is not even checked, metric is **denied** by chain.

If filter returns `neutral`, next filters decide what to do.
```yaml
filters:
- type: acceptKey
  startsWith: <prefix>
- type: denyKey
  endsWith: <suffix> # deny if metric key doesn't start with <prefix> and ends with <suffix>
- type: accept # accept the others (default) 
```