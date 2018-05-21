* [apply](#apply)
* [canConnectTo](#canconnectto)
* [directory](#directory)
* [fetch](#fetch)
* [file](#file)
* [group](#group)
* [httpGet](#httpget)
* [input](#input)
* [insertBlock](#insertblock)
* [replace](#replace)
* [replaceLine](#replaceline)
* [retry](#retry)
* [shell](#shell)
* [template](#template)
* [upload](#upload)
* [user](#user)
* [waitForPort](#waitforport)

## apply

#### Description
Execute an external closure within a current node context.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                                        |
| --------- | ------- | -------- | ------------- | -------------------------------------------------- |
| closure   | Closure | no       | empty         | a closure to run                                   |
| params    | Map     | yes      | empty map     | a map of properties to pass to the closure         |

##### Examples
'apply' action usage:
```groovy
def common_actions = {
  info "running common action on $node.id" // a node reference is available in the current context
  shell "sudo apt update -y"
  shell "sudo apt install tmux htop mc -y"
}

inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    apply closure: common_actions
  }
}
```

'apply' with a map of parameters:
```groovy
def install_packages = { params ->
  info "running common action on $node.id"
  shell "sudo apt update -y"
  params.packages.each {
    shell command: "sudo apt install $it -y"
  }
}

inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    apply {
      closure = install_packages
      params = [packages: ['htop', 'tmux', 'mc']]
    }
  }
}
```

'apply' actions defined in an external file:

update_hostname.groovy:
```groovy
return { params ->
  file {
   user = 'root'
   target = "/etc/hostname"
   content = params.hostname
   owner = 'root'
   group = 'root'
   node = '0644'
  }
}
```
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    def update_hostname = load 'update_hostname.groovy'
    apply {
      closure = update_hostname
      params = [hostname: 'myservice']
    }
  }
}
```

## canConnectTo

#### Description
Check if connectivity is avaiable for a TCP port.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description       |
| --------- | ------- | -------- | ------------- | ----------------- |
| host      | String  | no       | empty         | a host to connect |
| port      | Integer | no       | empty         | a port to connect |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'run a tomcat server', actions: {
    shell "docker run -d -p 8080:8080 tomcat"
    retry count: 10, delay: 2000, actions: {
      assert canConnectTo {
        host = node.host
        port = 8080
      }
    }
  }
}
```

## directory

#### Description
Create a new directory.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                       |
| --------- | ------- | -------- | ------------- | --------------------------------- |
| user      | String  | yes      | empty         | run the action as a specific user |
| target    | String  | no       | empty         | directory path                    |
| owner     | String  | yes      | empty         | set owner of the directory        |
| group     | String  | yes      | empty         | set group of the directory        |
| mode      | String  | yes      | empty         | mode of the directory             |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    directory {
      user = 'devops'
      target = '/etc/myservice'
      owner = 'myservice'
      group = 'myservice'
      mode = '0600'
    }
  }
}
```

## fetch

#### Description
Fetch a file from a remote node.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                       |
| --------- | ------- | -------- | ------------- | --------------------------------- |
| user      | String  | yes      | empty         | run the action as a specific user |
| source    | boolean | no       | empty         | file to fetch                     |
| target    | boolean | no       | empty         | destination file name             |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    fetch user: 'devops', source: '/var/log/syslog', target: '/tmp/syslog'
  }
}
```

## file

#### Description
Create a file with a specific content.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                       |
| ----------| ------- | -------- | ------------- | --------------------------------- |
| user      | String  | yes      | empty         | run the action as a specific user |
| target    | String  | no       | empty         | destination file name             |
| content   | String  | yes      | empty         | content to write to the file      |
| owner     | String  | yes      | empty         | set owner of the file             |
| group     | String  | yes      | empty         | set group of the file             |
| mode      | String  | yes      | empty         | mode of the file                  |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    file {
      user = 'devops'
      target = '/etc/myservice/config.conf'
      content = 'service.property=value'
      owner = 'devops'
      group = 'devops'
      mode = '600'
    }
  }
}
```

## group

#### Description
Create a new group.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                       |
| --------- | ------- | -------- | ------------- | --------------------------------- |
| user      | String  | yes      | empty         | run the action as a specific user |
| name      | String  | no       | empty         | group name                        |
| gid       | Integer | yes      | empty         | group id                          |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    group name: 'docker'
    group name: 'tomcat', gid: 1234
    group(user: 'devops') {
      name = 'devops'
      gid  = 7777
    }
  }
}
```

## httpGet

#### Description
Run a simple HTTP GET query.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description     |
| --------- | ------- | -------- | ------------- | --------------- |
| url       | String  | yes      | empty         | an endpoint URL |

#### Return value
| Attribute | Type        | Description     |
| --------- | ----------- | --------------- |
| code      | Integer     | an endpoint URL |
| content   | InputStream | a response body |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    def result = httpGet url: 'https://github.com/infrastructor'
    info "result code = $result.code"
  }
}
```

## input

#### Description
Read user input from the command line

#### Attributes
| Attribute | Type    | Optional | Default Value     | Description                                           |
| --------- | ------- | -------- | ----------------- | ----------------------------------------------------- |
| message   | String  | yes      | 'enter a value: ' | a message to show before input                        |
| secret    | boolean | yes      | false             | If true provided value are not shown during the input |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    def message = input message: 'please, provide a message: '
    info "this is not a secret: $message"
    def secret  = input message: 'please, provide a secret: ', secret: true
    info "this is a secret: $secret"
  }
}
```

## insertBlock

#### Description
Insert a block of text into a file

#### Attributes
| Attribute | Type         | Optional | Default Value | Description                             |
| ----------| ------------ | -------- | ------------- | --------------------------------------- |
| user      | String       | yes      | false         | run the action as a specific user          |
| block     | String       | no       | empty         | a text block to insert                  |
| position  | Enum Integer | yes      | START         | where to insert the block: START or END |
| target    | String       | no       | empty         | target file path                        |
| owner     | String       | yes      | empty         | set owner of the file                   |
| group     | String       | yes      | empty         | set group of the file                   |
| mode      | String       | yes      | empty         | mode of the file                        |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    insertBlock(user: 'devops') {
      block = 'property=value'
      position = END
      target = '/etc/myservice/myservice.conf'
      owner = 'myservice'
      group = 'myservice'
      mode = '600'
    }
  }
}
```

## replace

#### Description
Replace a text block in a file using regexp

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                                       |
| --------- | ------- | -------- | ------------- | ------------------------------------------------- |
| user      | String  | yes      | empty         | run the action as a specific user                 |
| regexp    | String  | no       | empty         | a regular expression to search a block to replace |
| content   | String  | yes      | empty         | a replacement content                             |
| all       | boolean | yes      | false         | if true replace all occurrences                   |
| target    | String  | no       | empty         | target file path                                  |
| owner     | String  | yes      | empty         | set owner of the file                             |
| group     | String  | yes      | empty         | set group of the file                             |
| mode      | String  | yes      | empty         | mode of the file                                  |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    file {
      target  = '/tmp/test.txt'
      content = """\
      line 1
      line 2
      """
    }

    replace {
      target  = '/tmp/test.txt'
      regexp  = /(?m)line/
      content = "another"
      all     = true
      owner   = 'myservice'
      group   = 'myservice'
      mode    = '600'
    }

    // content of /tmp/test.txt will be
    // another 1
    // another 2
  }
}
```

## replaceLine

#### Description
Replace a line in a text file regexp

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                                       |
| --------- | ------- | -------- | ------------- | ------------------------------------------------- |
| user      | String  | yes      | empty         | run the action as a specific user                 |
| target    | String  | no       | empty         | target file path                                  |
| regexp    | String  | no       | empty         | a regular expression to search a block to replace |
| line      | String  | yes      | empty         | a replacement content                             |
| owner     | String  | yes      | empty         | set owner of the file                             |
| group     | String  | yes      | empty         | set group of the file                             |
| mode      | String  | yes      | empty         | mode of the file                                  |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    replaceLine {
      target  = '/etc/myservice/myservice.conf'
      regexp  = /^line 2/
      line    = "new line"
      owner   = 'myservice'
      group   = 'myservice'
      mode    = '600'
    }
  }
}
```

## retry

#### Description
Try to successfully execute a set of actions with a specified number of attempts.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                              |
| --------- | ------- | -------- | ------------- | ---------------------------------------- |
| count     | boolean | yes      | 2             | a number of attempts                     |
| delay     | String  | yes      | 0             | a delay between attempts in milliseconds |
| actions   | String  | no       | empty         | a set of actions to run                  |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'run a tomcat server', actions: {
    shell "docker run -d -p 8080:8080 tomcat"
    retry count: 10, delay: 2000, actions: {
      assert canConnectTo {
        host = node.host
        port = 8080
      }
    }
  }
}
```

## shell

#### Description
Run a single shell command or a set of shell commands.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                       |
| --------- | ------- | -------- | ------------- | --------------------------------- |
| user      | String  | yes      | empty         | run the action as a specific user |
| command   | String  | no       | empty         | a command to run                  |

##### Examples
Single line execution mode will run specified command on a remote host directly with *sudo* word concatenation if a user is specified *user = 'someuser'*, e.g. *sudo -s -u $user command*:

```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    shell user: 'root', command: "apt update"
    shell "sudo apt update"
    shell(user: 'root') {
      command = 'apt update'
    }
    shell {
      user = 'root'
      command = 'apt update'
    }
  }
}
```
Multiline command execution is activated if a *next line* (\n) character is present in the command. In this case a specified command will be written to a temp file on a remote host first and then the file will be executed with *sh* interpreter: *sh /tmp/tempfile.sh* If *user* attribute is present the script will be executed as *sudo -s -u $user sh /tmp/tempfile.sh*:

```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    shell user: 'devops', command: """
      apt update
      apt install tmux htop -y
    """
  }
}
```

## template

#### Description
Create a text file based on given template.
groovy.text.SimpleTemplateEngine is used for template processing.

#### Attributes
| Attribute      | Type    | Optional | Default Value | Description                                  |
| -------------- | ------- | -------- | ------------- | -------------------------------------------- |
| user           | String  | yes      | empty         | run the action as a specific user               |
| source         | String  | no       | empty         | path to template file                        |
| bindings       | Map     | yes      | empty         | a map of properties to substitute with       |
| decryptionKey  | String  | no       | empty         | decryption key if the template was encrypted |
| decryptionMode | String  | no       | PART          | decryption mode: FULL or PART                |  
| target         | String  | no       | empty         | target file path                             |
| owner          | String  | yes      | empty         | set owner of the file                        |
| group          | String  | yes      | empty         | set group of the file                        |
| mode           | String  | yes      | empty         | mode of the file                             |

##### Examples
mytemplate.txt:
```
database.host=${databaseHost}
database.host=${databasePort}
```
Setup script:
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    template {
      source = 'mytemplate.txt'
      target = '/etc/myservice/myservice.conf'
      bindings = [
        databaseHost: "mydbhost",
        databasePort: 3306
      ]
      owner = 'devops'
      group = 'devops'
      mode = '600'
    }
  }
}
```
Result /etc/myservice/myservice.conf:
```
database.host=mydbhost
database.host=3306
```

## upload

#### Description
Upload a file or a folder to a remote host.

#### Attributes
| Attribute     | Type    | Optional | Default Value | Description                              |
| ------------- | ------- | -------- | ------------- | ---------------------------------------- |
| user          | String  | yes      | false         | run the action as a specific user           |
| source        | String  | no       | empty         | source file path                         |
| target        | String  | no       | empty         | target file path                         |
| includes      | String  | no       | empty         | include file pattern (e.g. **/*.conf)    |
| excludes      | String  | no       | empty         | exclude file pattern (e.g. *.conf)       |
| decryptionKey | String  | no       | empty         | decryption key if the file was encrypted |
| owner         | String  | yes      | empty         | set owner of the file                    |
| group         | String  | yes      | empty         | set group of the file                    |
| mode          | String  | yes      | empty         | mode of the file                         |

##### Examples
Upload a single file:
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    upload {
      user = 'devops'
      target = '/etc/myservice/config.conf'
      source = 'configs/config.conf' // a relative path can also be used
      owner = 'devops'
      group = 'devops'
      mode = '600'
    }
  }
}
```
Upload a folder:
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    upload {
      user = 'devops'
      target = '/etc/myservice/resources'
      source = 'myservice/resources'
      includes = '**/*.properties'
      owner = 'devops'
      group = 'devops'
      mode = '600'
    }
  }
}
```

## user

#### Description
Create a user.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                       |
| --------- | ------- | -------- | ------------- | --------------------------------- |
| user      | String  | yes      | empty         | run the action as a specific user |
| name      | String  | no       | empty         | user's name                       |
| uid       | String  | yes      | empty         | user's uid                        |
| shell     | String  | yes      | empty         | user's  shell                     |
| home      | String  | yes      | empty         | user's home directory             |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    user name: 'devops', uid: 1001, home: '/home/devops', shell: '/bin/bash'
  }
}
```

## waitForPort

Deprecated, see [canConnectTo](#canconnectto)

#### Description
Wait for a node's port is accepting connections.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                 |
| --------- | ------- | -------- | ------------- | --------------------------- |
| port      | Integer | no       | 0             | port to wait for            |
| deplay    | Integer | yes      | 1000          | delay between attempts (ms) |
| attempts  | Integer | yes      | 3             | amount of attempts          |

##### Examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.provision {
  task name: 'example', actions: {
    waitForPort(port: 22, delay: 5000, attempts: 50)
  }
}
```
