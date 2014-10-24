The purpose of this document is to describe the needed steps required for one to integrate cas-mfa into an existing CAS Maven overlay. 

### Versions
* This module is only compatible with `CAS v3.5.2.1`.
* The instructions here only address `CAS MFA v1.0.0-M6.`

### Requirements
* This module requires your CAS deployment to use the [JSON Service Registry](https://github.com/Unicon/cas-addons/wiki/Configuring-JSON-Service-Registry).
* Use the [cas-mfa-overlay][overlay] module as an example CAS overlay to configure yours. 

## Walkthrough

### Configure Dependencies
Configure your `pom.xml` in your CAS overlay to match [this pom.xml file][overlayPom]. Use this file as a baseline example to configure your own, when you add/remove dependencies for various support modules.

Be sure to apply the appropriate version for each of the cas-mfa dependencies. The version can be determined by looking at
[the appropriate version released in Maven Central repository](http://mvnrepository.com/artifact/net.unicon/cas-mfa).

At a minimum, be sure to include the following dependency in your overlay:

```xml
<dependency>
    <groupId>net.unicon</groupId>
    <artifactId>cas-mfa-web</artifactId>
    <version>${project.version}</version>
    <type>war</type>
</dependency>
```

#### `strong-two-factor` Authentication Method

Be sure to include the following dependency in your overlay:

```xml
 <dependency>
    <groupId>net.unicon</groupId>
    <artifactId>cas-mfa-s2f</artifactId>
    <version>${project.version}</version>
    <type>war</type>
</dependency>
```

#### `duo-two-factor` Authentication Method
Be sure to include the following dependency in your overlay:

```xml
 <dependency>
    <groupId>net.unicon</groupId>
    <artifactId>cas-mfa-duo-web</artifactId>
    <version>${project.version}</version>
    <type>war</type>
</dependency>
```

##### Properties
Adjust the following settings in your `cas.properties` file:

```properties
##
# Duo security 2fa authentication provider
# https://www.duosecurity.com/docs/duoweb#1.-generate-an-akey
#
# duo.api.host=
# duo.integration.key=
# duo.secret.key=
# duo.application.key=
```

#### `yubikey-two-factor` Authentication Method
Be sure to include the following dependency in your overlay:

```xml
 <dependency>
    <groupId>net.unicon</groupId>
    <artifactId>cas-mfa-yubikey-web</artifactId>
    <version>${project.version}</version>
    <type>war</type>
</dependency>
```

##### Properties
Adjust the following settings in your `cas.properties` file:

```properties
##
# YubiKey 2fa authentication provider
# https://upgrade.yubico.com/getapikey/
#
#yubikey.apiKey.id=
#yubikey.apiKey.secret=
```

### General MFA Properties
The following **optional** settings need not exist in your `cas.properties` file, but are available should you need them:

```properties
##
# Multifactor Authentication
#
# Define the attribute name whose value should be used
# to greet the user on the additional login prompts
#
# screen.mfa.greeting.userAttribute=firstName

##
# The principal attribute name to determine MFA authn flow
#
# mfa.method.userAttribute=authn_method

##
# Configuration file to host supported authn methods
#
# mfa.authn.methods.config.location=file:/etc/cas/authn-methods.conf

##
# Default authentication method to use for relying parties and
# services, if the service definition is unable to define the attribute
# (if the default service registry is used for instance),
# or if one authentication method should be forced globally on all.
#
# mfa.default.authn.method=
```

### MFA Messages
This module uses a set of customized messages that is presented in the MFA UI. These are [kept here][messages] under the heading ` Multifactor Authentication Messages`. You should add the set to your own language bundle.  

### Authentication Methods
Copy the [authn-methods.conf][authenticationMethods] file over to `/etc/cas` directory. Remove unneeded authentication methods per your configured dependencies, and adjust the rank for each.


[authenticationMethods]: https://github.com/Unicon/cas-mfa/blob/cas-mfa-1.0.0-M6/cas-mfa-overlay/etc/authn-methods.conf
[messages]: https://github.com/Unicon/cas-mfa/blob/cas-mfa-1.0.0-M6/cas-mfa-overlay/src/main/webapp/WEB-INF/classes/messages_en.properties
[overlay]: https://github.com/Unicon/cas-mfa/tree/cas-mfa-1.0.0-M6/cas-mfa-overlay
[overlayPom]: https://github.com/Unicon/cas-mfa/blob/cas-mfa-1.0.0-M6/cas-mfa-overlay/pom.xml