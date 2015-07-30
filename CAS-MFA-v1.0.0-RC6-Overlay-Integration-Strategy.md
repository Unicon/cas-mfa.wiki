The purpose of this document is to describe the needed steps required for one to integrate cas-mfa into an existing CAS Maven overlay. 

### Versions
* This module is only compatible with `CAS v3.6.0`.
* The instructions here only address `CAS MFA v1.0.0-RC6.`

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

#### `authy-two-factor` Authentication Method (experimental)
Be sure to include the following dependency in your overlay:

```xml
 <dependency>
    <groupId>net.unicon</groupId>
    <artifactId>cas-mfa-authy-web</artifactId>
    <version>${project.version}</version>
    <type>war</type>
</dependency>
```

#### `radius-two-factor` Authentication Method (experimental)
Be sure to include the following dependency in your overlay:

```xml
 <dependency>
    <groupId>net.unicon</groupId>
    <artifactId>cas-mfa-radius-web</artifactId>
    <version>${project.version}</version>
    <type>war</type>
</dependency>
```

#### `toopher-two-factor` Authentication Method (experimental)
Be sure to include the following dependency in your overlay:

```xml
 <dependency>
    <groupId>net.unicon</groupId>
    <artifactId>cas-mfa-toopher-web</artifactId>
    <version>${project.version}</version>
    <type>war</type>
</dependency>
```

### Properties & Settings
Review the following [properties file][properties] which hosts all MFA settings. There are some general settings related to the overall behavior of the module
as well as certain module-specific settings which are required for the integration to work (DuoSecurity, etc). Review each section, compare with your own
copy of the properties file and add changes as needed.

### MFA Messages
This module uses a set of customized messages that is presented in the MFA UI. These are [kept here][messages] under the heading ` Multifactor Authentication Messages`. You should add the set to your own language bundle.  

### Authentication Methods
Copy the [authn-methods.conf][authenticationMethods] file over to `/etc/cas` directory. Remove unneeded authentication methods per your configured dependencies, and adjust the rank for each.


[authenticationMethods]: https://github.com/Unicon/cas-mfa/blob/cas-mfa-1.0.0-RC6/cas-mfa-overlay/etc/authn-methods.conf
[messages]: https://github.com/Unicon/cas-mfa/blob/cas-mfa-1.0.0-RC6/cas-mfa-overlay/src/main/webapp/WEB-INF/classes/messages_en.properties
[overlay]: https://github.com/Unicon/cas-mfa/tree/cas-mfa-1.0.0-RC6/cas-mfa-overlay
[overlayPom]: https://github.com/Unicon/cas-mfa/blob/cas-mfa-1.0.0-RC6/cas-mfa-overlay/pom.xml
[properties]: https://github.com/Unicon/cas-mfa/blob/cas-mfa-1.0.0-RC6/cas-mfa-overlay/etc/cas.properties