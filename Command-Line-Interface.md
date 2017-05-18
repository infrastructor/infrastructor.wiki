# Command Line Interface

### > infrastructor help
Print usage information

### > infrastructor run
Run a specified provisioning script
Options

| Name | Description |
| ---- | ----------- |
| -f, --file | a file to run | 
| -v, -V, --variables | a variable (key=value) to pass to a script | 
| -l, --log | log level: 0 - off, 1 - info, 2 - error, 3 - debug. 2 is default |

Example:
```
infrastructor run -f mysetup.groovy --log 3 -v ARG_X=VALUE_X -v ARG_Y=VALUE_Y
```

### > infrastructor version
Print current version