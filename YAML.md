## Install YAML in Python
`pip install pyyaml`

## Load a YAML file in Python
```
with open('mysql.yml', 'r') as ymlfile:
    cfg = yaml.load(ymlfile)
```

## Show a YAML file in good format
`
print(yaml.dump(myaml, default_flow_style=False, default_style=''))
`

## Save a YAML object into file
```
with open('puzhen.yml','w') as outfile:
     yaml.dump(myaml, outfile, default_flow_style=False)
```

## Explicit document
[click here](http://yaml.readthedocs.io/en/latest/example.html)