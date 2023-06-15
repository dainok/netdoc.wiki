NetDoc needs to login with read only privileges to discoverable devices. This chapter describe how to configure a minimal access to supported devices.

## Cisco IOS and IOX XE

NetDoc access to Cisco IOS and IOS XE devices via SSH using username and password.

~~~
hostname switch1
ip domain-name example.com
crypto key generate rsa modulus 2048
ip ssh version 2
username netdoc privilege 15 password netdoc
line vty 0 4
 transport input ssh
~~~

Security notes:

* Read-only users are not able to read running config. Maximum privileges are required.
* AAA new model should be used in production environments.

## Cisco NXOS

NetDoc access to Cisco NXOS via SSH using username and password.

~~~
~~~

## Cisco XR

NetDoc access to Cisco XR devices via SSH using username and password.

~~~
~~~

## HPE Comware

NetDoc access to HPE Comware devices via SSH using username and password.

~~~
~~~

## Linux

NetDoc access to Linux devices via SSH using username and password.

~~~
~~~
