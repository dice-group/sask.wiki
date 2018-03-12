The definition of the workflow datastructure is used to transfer workflows between the components. We would like to use a simplified version in the first development stage and later use a more complex version. It consists of a triple of the identifier of data source, extractor and target graph. Is transmitted in json format

## Simple example

```json
{
    "data" : "file",
    "extractor" : "fox",
    "targetgraph" : "thegraph"
}
```


## Complex example
```json
{
    "links":[
        {
            "fromConnector":"A",
            "toConnector":"B",
            "fromOperator":"A_a",
            "toOperator":"B_a"
        }
    ],
    "operators":{
        "id1":{
            "properties":{
                "id":"id1",
                "content":"/text.txt",
                "type":"file",
                "outputs":{
                    "out1":{
                        "label":"NL"
                    }
                }
            }
        }
    }
}