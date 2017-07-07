* [apply](#apply)
* [directory](#directory)
* [fetch](#fetch)
* [file](#file)
* [upload](#upload)
* [group](#group)
* [input](#input)
* [insertBlock](#insertblock)
* [replaceLine](#replaceline)
* [shell](#shell)
* [template](#template)
* [user](#user)
* [waitForPort](#waitforport)

## apply
Execute an external script

| Attribute | Type   | Optional | Default Value | Description           |
| --------- | ------ | -------- | ------------- | --------------------- |
| file      | String | no       | false         | run command with sudo |
| bindings  | Map    | yes      | empty         | a map of properties to pass to external script |

##### examples
update_hostname.groovy:
```groovy
info 'updating hostnames'
file {
 sudo = true
 target = "/etc/hostname"
 content = hostname // 'hostname' property will be provided with apply:bindings
 owner = 'root'
 group = 'root'
 node = '0644'
}
```
'apply' action usage: 
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    apply {
      file = 'update_hostname.groovy'
      bindings = [hostname: 'myservice']
    }
  }
}
```

## directory
Create a new directory.

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| target | String | no | empty | directory path |
| owner | String | yes | empty | set owner of the directory |
| group | String | yes | empty | set group of the directory |
| mode | String | yes | empty  | mode of the directory  |

##### examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    directory {
      sudo = true
      target = '/etc/myservice'
      owner = 'myservice'
      group = 'myservice'
      mode = '0600'
    }
  }
}
```

## fetch
Fetch a file from remote node.

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| source | boolean | no | empty | file to fetch |
| target | boolean | no | empty | destination file name |

##### examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    fetch sudo: true, source: '/var/log/syslog', target: '/tmp/syslog'
  }
}
```

## file
Create a file with a specific content.

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| target | String | no | empty | destination file name |
| content | String | yes | empty | content to write to the file |
| owner | String | yes | empty | set owner of the file |
| group | String | yes | empty | set group of the file |
| mode | String | yes | empty  | mode of the file |

##### examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    file {
      sudo = true
      target = '/etc/myservice/config.conf'
      content = 'service.property=value'
      owner = 'devops'
      group = 'devops'
      mode = '600'
    }
  }
}
```

## upload
Upload a file to a host.

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| source | String | no | empty | source file path |
| target | String | no | empty | target file path |
| decryptionKey | String | no | empty | decryption key if the file was encrypted |
| owner | String | yes | empty | set owner of the file |
| group | String | yes | empty | set group of the file |
| mode | String | yes | empty  | mode of the file |

##### examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    upload {
      sudo = true
      target = '/etc/myservice/config.conf'
      source = 'configs/config.conf' // a relative path can also be used
      owner = 'devops'
      group = 'devops'
      mode = '600'
    }
  }
}
```

## group
Create a group.

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| name | String | no | empty | group name |
| gid | Integer | yes | empty | group id |

##### examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    group name: 'docker'
    group name: 'tomcat', gid: 1234
    group(sudo: true) {
      name = 'devops'
      gid  = 7777
    }
  }
}
```

## input
Read user input from the command line

| Attribute | Type    | Optional | Default Value     | Description           |
| --------- | ------- | -------- | ----------------- | --------------------- |
| message   | String  | yes      | 'enter a value: ' | a message to show before input |
| secret    | boolean | yes      | false             | If true provided value are not shown during the input |

##### examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    def message = input message: 'please, provide a message: '
    info "this is not a secret: $message"
    def secret  = input message: 'please, provide a secret: ', secret: true
    info "this is a secret: $secret"
  }
}
```

## insertBlock
Insert a block of text into a file

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| block | String | no | empty | a text block to insert |
| position | Enum Integer | yes | START | where to insert the block: START or END |
| target | String | no | empty | target file path |
| owner | String | yes | empty | set owner of the file |
| group | String | yes | empty | set group of the file |
| mode | String | yes | empty  | mode of the file |

##### examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    insertBlock(sudo: true) {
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
Replace a text block in a file using regexp

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| regexp | String | no | empty | a regular expression to search a block to replace |
| content | String | yes | empty | a replacement content |
| all | boolean | yes | false | if true replace all occurrences |
| target | String | no | empty | target file path |
| owner | String | yes | empty | set owner of the file |
| group | String | yes | empty | set group of the file |
| mode | String | yes | empty  | mode of the file |

##### examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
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
Replace a line in a text file regexp

| Attribute | Type | Optional | Default Value | Description |
| --------- | ---- | -------- | ------------- | ----------- |
| sudo   | boolean | yes | false | run command with sudo |
| target | String  | no  | empty | target file path |
| regexp | String  | no  | empty | a regular expression to search a block to replace |
| line   | String  | yes | empty | a replacement content |
| owner  | String  | yes | empty | set owner of the file |
| group  | String  | yes | empty | set group of the file |
| mode   | String  | yes | empty | mode of the file |

##### examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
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

## shell
Run a shell command.

| Attribute | Type | Optional | Default Value | Description |
| --------- | ---- | -------- | ------------- | ----------- |
| sudo      | boolean | yes | false | run command with sudo |
| command   | String  | no  | false | a command to run |

##### examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    shell sudo: true, command: "apt update"
    shell "sudo apt update"
    shell(sudo: true) {
      command = 'apt update'
    }
    shell {
      sudo = true
      command = 'apt update'
    }
  }
}
```

## template
Create a text file based on given template.
groovy.text.SimpleTemplateEngine is used for template processing.

| Attribute | Type | Optional | Default Value | Description |
| -------------- | ------ | -------- | ------------- | ---------------- |
| sudo | boolean | yes | false | run command with sudo |
| source | String | no | empty | path to template file |
| bindings | Map | yes | empty | a map of properties to substitute with |
| decryptionKey | String | no | empty | decryption key if the template was encrypted |
| decryptionMode | String | no | PART | decryption mode: FULL or PART |  
| target | String | no | empty | target file path |
| owner | String | yes | empty | set owner of the file |
| group | String | yes | empty | set group of the file |
| mode | String | yes | empty  | mode of the file |

##### examples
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
}.setup {
  nodes {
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

## user
Create a user.

| Attribute | Type | Optional | Default Value | Description |
| --------- | ---- | -------- | ------------- | ----------- |
| sudo  | boolean | yes | false | run command with sudo |
| name  | String  | no  | empty | user's name |
| uid   | String  | yes | empty | user's uid |
| shell | String  | yes | empty | user's  shell |
| home  | String  | yes | empty | user's home directory |

##### examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    user name: 'devops', uid: 1001, home: '/home/devops', shell: '/bin/bash'
  }
}
```

## waitForPort
Wait for a node's port is accepting connections.

| Attribute | Type | Optional | Default Value | Description |
| --------- | ---- | -------- | ------------- | ----------- |
| port      | Integer | no  | 0 | port to wait for |
| deplay    | Integer | yes | 1000  | delay between attempts (ms) |
| attempts  | Integer | yes | 3     | amount of attempts |

##### examples
```groovy
inlineInventory {
  node {
    host = 'localhost'
    port = 10022
    username = 'devops'
    password = 'devops'
  }
}.setup {
  nodes {
    waitForPort(port: 22, delay: 5000, attempts: 50)
  }
}
```
