# External configuration
It is possible to load configurations from external file so multiple provisioning scripts can reuse them.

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
To load a configuration file we can use _config_ utility function. It can be called from any place in the provisioning script. The _config_ needs only one parameter - a path to a configuration file to load:
```groovy
def configuration = config 'configuration_example.groovy'

inlineInventory { // ...
}.provision {
  task {
    temaplte {
      // ...
      bindings = [
        dbhost: configuration.env.live.dbhost
        dbport: configuration.env.live.dbport
      ]
    }
  }
}

```
