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
            "fromOperator":"id_1",
            "toOperator":"id_2"
        }
    ],
    "operators":{
        "id_1":{
            "properties":{
                "id":"id_1",
                "content":"/text.txt",
                "type":"file",
                "outputs":{
                    "A":{
                        "label":"NL"
                    }
                }
            }
        },
        "id_2":{
            "properties":{
                "id":"id_2",
                "content":"FRED-MS",
                "type":"extractor",
                "input":{
                    "B":{
                        "label":"RDF"
                    }
                }
            }
        }
    }
}