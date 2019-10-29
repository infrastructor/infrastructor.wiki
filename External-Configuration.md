It is possible to load configurations from an external file. This makes the configuration files reusable between multiple provisioning scripts.

### Loading configuration files with 'config' function
Configuration file example (configuration_example.groovy):
```groovy
env {
  live {
    dbhost = 'live.db.infrastructor.io'
    dbport = 3306
  }
  test {
    dbhost = 'test.db.infrastructor.io'
    dbport = 3306
  }
}
```
To load a configuration file we can use `config` utility function which uses ConfigSlurper. It can be called from any place in the provisioning script. The `config` function needs only one parameter - a path to a configuration file to load:
```groovy
def configuration = config 'configuration_example.groovy'

inlineInventory { // ...
}.provision {
  task name: 'example', actions: {
    template {
      // ...
      bindings = [
        dbhost: configuration.env.live.dbhost
        dbport: configuration.env.live.dbport
      ]
    }
  }
}
```

### System wide configuration 'settings.groovy'
System wide settings are located in the `${user.home}/.infrastructor/settings.groovy`. This file is also loaded with ConfigSlurper when provisioning is starting up. 

Settings file example:
```groovy
env {
  live {
    dbhost = 'live.db.infrastructor.io'
    dbport = 3306
  }
  test {
    dbhost = 'test.db.infrastructor.io'
    dbport = 3306
  }
}
```
These properties are directly accessible by a provisioning script with a predefined `configuration` variable:
```groovy
inlineInventory { // ...
}.provision {
  task name: 'example', actions: {
    template {
      // ...
      bindings = [
        dbhost: configuration.env.live.dbhost
        dbport: configuration.env.live.dbport
      ]
    }
  }
}
```
### System wide configuration and command line parameters
It is possible override default settings with command line parameters.

Settings file example:
```groovy
message = 'message from settings.groovy'
```
provisioning_script.groovy:
```groovy
inlineInventory { // ...
}.provision {
  task name: 'example', actions: {
    info "message: $message"
  }
}
```

```
$ infrastructor run -f provisioning_script.groovy
message: message from settings.groovy
```
```
$ infrastructor run -f provisioning_script.groovy -v message="message from CLI"
message: message from CLI
```

### Settings profiles
Data in the `settings.groovy` can be grouped by profiles.

Let's define 2 profiles `test` and `live` in the `settings.groovy`:
```groovy
test {
  AWS_ACCESS_KEY_ID = "XXXXX"
  AWS_ACCESS_SECRET_KEY = "YYYYYY"
  AWS_REGION = "ZZZZZ"
}
live {
  AWS_ACCESS_KEY_ID = "AAAAA"
  AWS_ACCESS_SECRET_KEY = "BBBBB"
  AWS_REGION = "CCCCC"
}
```
To activate a specific profile `-P` or `--profile` parameters can be used:
```
$ infrastructor run -f provisioning_script.groovy -P live
```
```
$ infrastructor run -f provisioning_script.groovy --profile test
```



