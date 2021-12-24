### List of available actions
| Action                              | Description                                                 |
| ----------------------------------- | ----------------------------------------------------------- |
| [action](#action)                   | register a custom action in the node execution context      |
| [apply](#apply)                     | run a closure within current node context                   |
| [canConnectTo](#canconnectto)       | check TCP port connectivity                                 |
| [config](../External-Configuration) | parse a configuration file using ConfigSlurper              |
| [directory](#directory)             | create a new directory on a remote host                     |
| [fetch](#fetch)                     | fetch a file from a remote host                            |
| [file](#file)                       | create a new file with a specified content                  |
| [group](#group)                     | create a group on a remote host                             |
| [httpGet](#httpget)                 | a basic HTTP GET call                                       |
| [input](#input)                     | ask for user input: a plain value or a secret               |
| [insertBlock](#insertblock)         | insert a block of text to a file specified on a remote host |
| [replace](#replace)                 | replace a text block in a file using a regexp               |
| [replaceLine](#replaceline)         | replace a line in a text file on a remote host              |
| [retry](#retry)                     | tries to execute a code block for a specified times         |
| [shell](#shell)                     | run a shell command on a remote host                        |
| [template](#template)               | run a shell command on a remote host                        |
| [upload](#upload)                   | upload a file to a remote host                              |
| [user](#user)                       | create a user on a remote host                              |


## action
available since version 0.1.9

#### Description
Registers a [custom action](../How-to-create-custom-actions) in the node execution context. 

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                                                 |
| --------- | ------- | -------- | ------------- | ----------------------------------------------------------- |
| name      | String  | no       | empty string  | a name of an action                                         |
| closure   | Closure | yes      | null          | a closure to run (either a closure or a file must be specified) |
| file      | String  | yes      | null          | a file with a closure (either a closure or a file must be specified) |

#### Examples
##### registration of a local closure
```groovy
// custom action definition 
action name: 'print_uptime', closure: {
  def result = shell 'uptime'
  info "$node.id uptime: ${result.output.trim()}"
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
    // the custom action is available in the node execution context
    print_uptime() 
  }
}

inventory.shutdown()
```
##### registration of an external closure
_myaction.groovy:_
```groovy
// custom action definition 
return {
  def result = shell 'uptime'
  info "$node.id uptime: ${result.output.trim()}"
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
  action name: 'print_uptime', file: 'myaction.groovy'
  task name: 'example', actions: {
    // the custom action is available in the node execution context
    print_uptime() 
  }
}

inventory.shutdown()
```

## apply

#### Description
Execute an external closure within a current node execution context.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                                        |
| --------- | ------- | -------- | ------------- | -------------------------------------------------- |
| closure   | Closure | no       | empty         | a closure to run                                   |
| params    | Map     | yes      | empty map     | a map of properties to pass to the closure         |

#### Examples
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

'apply' actions which are defined in an external file:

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
Check if connectivity is available for a TCP port.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description       |
| --------- | ------- | -------- | ------------- | ----------------- |
| host      | String  | no       | empty         | a host to connect |
| port      | Integer | no       | empty         | a port to connect |

#### Examples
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
| sudopass  | String  | yes      | empty         | sudo password                     |
| target    | String  | no       | empty         | directory path                    |
| owner     | String  | yes      | empty         | set owner of the directory        |
| group     | String  | yes      | empty         | set group of the directory        |
| mode      | String  | yes      | empty         | mode of the directory             |


#### Examples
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
Fetch a file from a remote host.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                       |
| --------- | ------- | -------- | ------------- | --------------------------------- |
| user      | String  | yes      | empty         | run the action as a specific user |
| sudopass  | String  | yes      | empty         | sudo password                     |
| source    | String  | no       | empty         | file to fetch                     |
| target    | String  | no       | empty         | destination file name             |

#### Examples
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
| sudopass  | String  | yes      | empty         | sudo password                     |
| target    | String  | no       | empty         | destination file name             |
| content   | String  | yes      | empty         | content to write to the file      |
| owner     | String  | yes      | empty         | set owner of the file             |
| group     | String  | yes      | empty         | set group of the file             |
| mode      | String  | yes      | empty         | mode of the file                  |

#### Examples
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
| sudopass  | String  | yes      | empty         | sudo password                     |
| name      | String  | no       | empty         | group name                        |
| gid       | Integer | yes      | empty         | group id                          |

#### Examples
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

#### Examples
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
Read user input from the command line.

#### Attributes
| Attribute | Type    | Optional | Default Value     | Description                                            |
| --------- | ------- | -------- | ----------------- | ------------------------------------------------------ |
| message   | String  | yes      | 'enter a value: ' | an input request message                               |
| secret    | boolean | yes      | false             | if true, provided value are not shown during the input |

#### Examples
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
Insert a block of text into a file.

#### Attributes
| Attribute | Type           | Optional | Default Value | Description                             |
| ----------| -------------- | -------- | ------------- | --------------------------------------- |
| user      | String         | yes      | empty         | run the action as a specific user       |
| sudopass  | String         | yes      | empty         | sudo password                           |
| block     | String         | no       | empty         | a text block to insert                  |
| position  | Enum / Integer | yes      | START         | where to insert the block: START or END |
| target    | String         | no       | empty         | target file path                        |
| owner     | String         | yes      | empty         | set owner of the file                   |
| group     | String         | yes      | empty         | set group of the file                   |
| mode      | String         | yes      | empty         | mode of the file                        |

#### Examples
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
Replace a text block in a file using a regexp.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                                            |
| --------- | ------- | -------- | ------------- | ------------------------------------------------------ |
| user      | String  | yes      | empty         | run the action as a specific user                      |
| sudopass  | String  | yes      | empty         | sudo password                                          |
| regexp    | String  | no       | empty         | a regular expression to search a text block to replace |
| content   | String  | yes      | empty         | a replacement content                                  |
| all       | boolean | yes      | false         | if 'true' replace all occurrences                      |
| target    | String  | no       | empty         | a target file path                                     |
| owner     | String  | yes      | empty         | set owner of the file                                  |
| group     | String  | yes      | empty         | set group of the file                                  |
| mode      | String  | yes      | empty         | mode of the file                                       |

#### Examples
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
Replace a line in a text file using a regexp.

#### Attributes
| Attribute | Type    | Optional | Default Value | Description                                               |
| --------- | ------- | -------- | ------------- | --------------------------------------------------------- |
| user      | String  | yes      | empty         | run the action as a specific user                         |
| sudopass  | String  | yes      | empty         | sudo password                                             |
| target    | String  | no       | empty         | a target file path                                        |
| regexp    | String  | no       | empty         | a regular expression to search for a text line to replace |
| line      | String  | yes      | empty         | a replacement content                                     |
| owner     | String  | yes      | empty         | set owner of the file                                     |
| group     | String  | yes      | empty         | set group of the file                                     |
| mode      | String  | yes      | empty         | mode of the file                                          |

#### Examples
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

#### Examples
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
| Attribute | Type    | Optional | Default Value | Description                          |
| --------- | ------- | -------- | ------------- | ------------------------------------ |
| user      | String  | yes      | empty         | run the action as a specific user    |
| sudopass  | String  | yes      | empty         | sudo password                        |
| failfast  | Boolean | yes      | true          | stop execution if exit code is not 0 |
| command   | String  | no       | empty         | a command to run                     |

#### Examples
Single line execution mode will run the specified command on a remote host with *sudo* word concatenation if a user is set *user = 'someuser'*, e.g. *sudo -s -u $user command*:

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
The multiline command execution will be activated if a *next line* (\n) character is present in the command. In this case a specified command will be written to a temporary file on a remote host first and then the file will be run with *sh* interpreter: *sh /tmp/tempfile.sh* If *user* attribute is present the script will be run as *sudo -s -u $user sh /tmp/tempfile.sh*:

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
Create a text file based on a given template using groovy.text.SimpleTemplateEngine template processor.

#### Attributes
| Attribute      | Type    | Optional | Default Value | Description                                    |
| -------------- | ------- | -------- | ------------- | ---------------------------------------------- |
| user           | String  | yes      | empty         | run the action as a specific user              |
| sudopass       | String  | yes      | empty         | sudo password                                  |
| source         | String  | no       | empty         | a path to template file                        |
| bindings       | Map     | yes      | empty         | a map of properties to substitute with         |
| decryptionKey  | String  | no       | empty         | a decryption key if the template was encrypted |
| decryptionMode | String  | no       | PART          | decryption mode: FULL or PART                  |  
| target         | String  | no       | empty         | a target file path                             |
| owner          | String  | yes      | empty         | set owner of the file                          |
| group          | String  | yes      | empty         | set group of the file                          |
| mode           | String  | yes      | empty         | mode of the file                               |

#### Examples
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
| Attribute     | Type    | Optional | Default Value | Description                                  |
| ------------- | ------- | -------- | ------------- | -------------------------------------------- |
| user          | String  | yes      | empty         | run the action as a specific user            |
| sudopass      | String  | yes      | empty         | sudo password                                |
| source        | String  | no       | empty         | a source file path                           |
| target        | String  | no       | empty         | a target file path                           |
| includes      | String  | no       | empty         | include file pattern (e.g. **/*.conf)        |
| excludes      | String  | no       | empty         | exclude file pattern (e.g. *.conf)           |
| decryptionKey | String  | no       | empty         | a decryption key (if the file was encrypted) |
| owner         | String  | yes      | empty         | set owner of the file                        |
| group         | String  | yes      | empty         | set group of the file                        |
| mode          | String  | yes      | empty         | mode of the file                             |

#### Examples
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
| sudopass  | String  | yes      | empty         | sudo password                     |
| name      | String  | no       | empty         | user's name                       |
| uid       | String  | yes      | empty         | user's uid                        |
| shell     | String  | yes      | empty         | user's shell                      |
| home      | String  | yes      | empty         | user's home directory             |

#### Examples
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
