# Command Line Interface

### > infrastructor help
Print usage information

### > infrastructor run
Run a specified provisioning script

#### Options:

| Name | Description |
| ---- | ----------- |
| -f, --file | a file to run | 
| -v, -V, --variable | a variable (key=value) to pass to a script | 
| -l, --log | log level: 0 - off, 1 - info, 2 - error, 3 - debug. 2 is default |

#### Example:
```
infrastructor run -f mysetup.groovy --log 3 -v ARG_X=VALUE_X -v ARG_Y=VALUE_Y
```

### > infrastructor version
Print current version

### > infrastructor encrypt
Encrypt specified files using AES cipher + Base64 encoding

#### Options:

| Name | Description |
| ---- | ----------- |
| -f, --file | file or directory to encrypt | 
| -p, --password | activate an encryption password request | 
| -m, --mode | decryption mode: FULL or PART. default: FULL | 
| -l, --log | log level: 0 - off, 1 - info, 2 - error, 3 - debug. 2 is default |

#### Example:
```
infrastructor encrypt -f service.properties -p
```

### > infrastructor decrypt
Decrypt specified files using AES cipher + Base64 encoding

#### Options:

| Name | Description |
| ---- | ----------- |
| -f, --file | file or directory to decrypt | 
| -p, --password | activate a decryption password request | 
| -m, --mode | decryption mode: FULL or PART. default: FULL | 
| -l, --log | log level: 0 - off, 1 - info, 2 - error, 3 - debug. 2 is default |

#### Example:
```
infrastructor decrypt -f service.properties -p
```