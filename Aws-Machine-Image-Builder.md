Aws Machine Image Builder helps to create a customized machine image which can be used later to launch an EC2 instance. The image builder launches a temporary EC2 instance, runs provisioning tasks and then builds an AMI based on it. As a final step the temporary instance can be terminated.  

##### Example:
```groovy
def imageId = awsMachineImage {
  awsAccessKeyId     = AWS_ACCESS_KEY_ID
  awsAccessSecretKey = AWS_SECRET_ACCESS_KEY
  awsRegion          = 'eu-central-1'
  imageName          = 'my-image'
  usePublicIp        = true
  terminateInstance  = true
  node {
    name             = 'dummy'
    imageId          = 'ami-12345678'
    instanceType     = 't2.micro'
    subnetId         = 'subnet-12345678'
    keyName          = 'my_ssh_key'
    securityGroupIds = ['sg-12345678']
    username         = 'ubuntu'
    keyfile          = 'path/to/a/keyfile.pem'
    blockDeviceMapping {
      name                = '/dev/sda1'
      volumeSize          = 16
      volumeType          = 'gp2'
      deleteOnTermination = true
    }
  }
}.build {
  task name: 'install common packages', actions: {
    info 'wating for SSH connection'
    retry count: 50, delay: 5000, actions: {
      assert canConnectTo {
        host = node.host
        port = 22
      }
    }

    info 'installing docker'
    shell sudo: true, command: '''
        curl -Ssl https://get.docker.com | sh
        usermod -aG docker ubuntu
      '''
  }
}

info "IMAGE ID: $imageId"
```

The example above can be run with the Infrastructor CLI:

```
$ infrastructor run -f example.groovy -v AWS_ACCESS_KEY_ID=*** -v AWS_SECRET_ACCESS_KEY=***
```

