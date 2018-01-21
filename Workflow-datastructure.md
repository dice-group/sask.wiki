The definition of the workflow datastructure is used to transfer workflows between the components. We would like to use a simplified version in the first version. It consists of a triple of the identifier of data source, extractor and target graph. Is transmitted in json format

## Example

```json
{ "data" : "file", "extractor" : "fox", "targetgraph" : "thegraph"}
```