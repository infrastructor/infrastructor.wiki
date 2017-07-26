# Command Line Interface
List of currently implemented commands:
* [help](#help)
* [version](#version)
* [run](#run)
* [encrypt](#encrypt)
* [decrypt](#decrypt)

## help

#### Description
Print usage information

#### Examples
```
$ infrastructor help
```

***

## version

#### Description
Print current version

#### Examples
```
$ infrastructor version
```

***

## run

#### Description
Run a specified provisioning script

#### Options
| Name               | Description                                                      |
| ------------------ | ---------------------------------------------------------------- |
| -f, --file         | a file to run                                                    | 
| -P, --profile      | a settings profile to activate                                   | 
| -v, -V, --variable | a variable (key=value) to pass to a script                       | 
| -l, --log          | log level: 0 - off, 1 - info, 2 - error, 3 - debug. 2 is default |

#### Example:
```
$ infrastructor run -f mysetup.groovy --log 3 -v ARG_X=VALUE_X -v ARG_Y=VALUE_Y
```
***

## encrypt

#### Description
Encrypt specified files using AES cipher + Base64 encoding

#### Options
| Name       | Description                                                      |
| ---------- | ---------------------------------------------------------------- |
| -f, --file | file or directory to encrypt                                     | 
| -m, --mode | decryption mode: FULL or PART. default: FULL                     | 
| -l, --log  | log level: 0 - off, 1 - info, 2 - error, 3 - debug. 2 is default |

#### Examples
```
$ infrastructor encrypt -f service.properties
```

***

## decrypt

#### Description
Decrypt specified files using AES cipher + Base64 encoding

#### Options
| Name       | Description                                                      |
| ---------- | ---------------------------------------------------------------- |
| -f, --file | file or directory to decrypt                                     | 
| -m, --mode | decryption mode: FULL or PART. default: FULL                     | 
| -l, --log  | log level: 0 - off, 1 - info, 2 - error, 3 - debug. 2 is default |

#### Examples
```
$ infrastructor decrypt -f service.properties
```

***