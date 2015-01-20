Install [the tool](https://github.com/kickstarter/build-ubuntu-ami) and setup your environment:
```
sudo gem install build-ubuntu-ami

# Configure your AWS credentials
#:default:
#  :aws_access_key_id:     ...
#  :aws_secret_access_key: ...
editor ~/.fog
```

Define how you want the AMI to behave:

```
# Edit your customization script
editor base_install.sh
```

Build the AMI (in one command!)

```
# Build your AMI
#    Make sure you have a security group called "build"
#    Make sure you have a keypair called "build"
#    --brand just specifies how the AMI name begins
build-ubuntu-ami base_install.sh --group=build --key_name=build \
                 --brand=collector --size=25 --codename=trusty \
                 --flavor=m3.medium
```

This process takes considerable time (around 8min with m1.small), a couple of hints:

 * The original user-data script already does a apt-get update and dist-upgrade so no need to do it again in your customization script.
 * You can use -f, --flavor=FLAVOR AWS instance type (m1.small) to change the size of the instance used to create your AMI. The bigger the size, the faster the process (and you need to pay more).
 * When the process is done you should [find your AMI here](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Images:)
 * The AMI is private which is exactly what we wanted

Once the AMI is ready, change [your `ami` configuration](https://github.com/andresriancho/collector/blob/master/examples/w3af/config.yml#L7)