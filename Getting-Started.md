#Getting Started

## Get the Source Code

Since the project code is hosted on Github and managed by the [Git source control system](http://git-scm.com/downloads), you have the following options to download the codebase:

1. [Download](https://github.com/Unicon/cas-mfa/archive/master.zip) the `master` branch as a ZIP archive.
2. If you are in a Windows environment and have "[Github for Windows](http://windows.github.com/)" installed, you can directly clone the repo using [the following link](github-windows://openRepo/https://github.com/Unicon/cas-mfa)
3. Alternatively, using your favorite Git client you can directly clone the repository using the following command: `git clone https://github.com/Unicon/cas-mfa.git cas-mfa` 

##Software Dependencies

In order to fully build and deploy this project, the following software dependencies are required:

* [Apache Maven](http://maven.apache.org): Maven is responsible for managing the project's build and dependency resolution. The build requires that you have, at minimum, installed the version `3.0.0`. You will also need to create the environment variable `MAVEN_HOME` that points to the directory of your Maven installation. You should also add the `$MAVEN_HOME/bin` directory to your `$PATH` environment variable so that you can easily run the `mvn` from the command prompt. The Maven is build is managed by a parent `pom.xml` file at the root of the project directory which orchestrates the entire build by having to invoke other child `pom.xml` files that each sub module presents locally. 

	Test the installation by running `mvn --version` from the command prompt.

* [Apache Tomcat](http://tomcat.apache.org): The preferred server environment for deployment, which is to host the final `WAR` file produced by a successful build. The recommended version to install is `7.0.42`. **You should also configure the server environment to have `SSL/HTTPS` enabled.**

* [Apache Ant](http://ant.apache.org): The project also provides an ANT `build.xml` file primarily for convenience. Invoking the ANT build will not only invoke the Maven build first, but also will prepare the overlay by automating some of the manual post-build tasks such that the final artifacts would be ready for immediate deployment into your preferred servlet container of choice. Much like Maven, you'll need to prepare an `$ANT_HOME` environment variable that points to the ANT installation directory and add `$ANT_HOME/bin` to your `$PATH` variable. The recommended version to install at minimum is `1.8.3`. 

	Test the installation by running `ant --version` from the command prompt. If you wish see what tasks the ANT build offers, navigate to the project root directory where the `build.xml` file lives, and run `ant help`.

* [Java](http://java.com): At minimum, you should have `1.6` installed. Configure the `$JAVA_HOME` environment variable to point to your JDK and/or JRE installation, and add `$JAVA_HOME/bin` to your $PATH variable. 

	Test the installation by running `java --version` from the command prompt.

## Project Structure

This project is currently structured as three sub-projects:

* `cas-mfa-java:` Java classes and interfaces that build to a .jar
* `cas-mfa-web:` Web components (JSPs, Spring Web Flow configuration, etc.) that build to a .war. These Web components can depend on the `cas-mfa-java.jar`
* `webapp-overlay-example:` An example of how a CAS adopter would compose a local good-practices maven overlay configuration to build a localized CAS server incorporating the features in this project.

## Build

This project is currently configured to integrate with CAS server `v3.5.2`.

###Maven Build
From the command line at the project root directory, run `mvn clean package`. The final produced `cas.war` file will be available at `webapp-overlay-example/target/cas.war` which you can then drop into server environment's `webapps` directory. 

####Post-build Tasks
With the maven build, simple deployment of the WAR file is not enough. You will need to manually prepare the deployment environment as such:

* Always ensure that all previously deployed instances of the WAR file and exploded directories are cleaned and deleted.
* Preferably, delete all previously generated log files to start afresh after every deployment. This will ease troubleshooting, should you run into any errors. 
* Create the `etc/cas` directory if one already does not exists and copy the contents of `webapp-overlay-example/etc` directory over to the new location. This includes a number of `.properties` and `.conf` file required by the CAS overlay. 

###ANT Build
Modify the `build.xml` ANT build with the following changes:

* Adjust the `catalina.home` property to point to where you have Apache Tomcat software installed.
* Review the `cas.resources.dir` property which should by default point to a `etc/cas` directory created at the root. 

Then simply run `ant deploy`. The build will automatically create and copy of the `WAR` file, and will prepare the environment for deployment by copying the configuration to the appropriate locations. There are no other post-build tasks. 

### Build Status

* [![Build Status](https://secure.travis-ci.org/Unicon/cas-mfa.png)](http://travis-ci.org/Unicon/cas-mfa)
* [ ![Codeship Status for Unicon/cas-mfa](https://www.codeship.io/projects/0bbd72d0-b74c-0130-d193-1eff452fc99e/status?branch=master)](https://www.codeship.io/projects/4315)

##Configuration

* Navigate to the `etc/cas` directory and adjust the `server.name` property in the `cas.properties` file, as is appropriate for your environment. 

* You may also want to review the logging configuration and its level that is provided by the `log4j.xml` file.

* The project provides a JSON-based flat file in order to manage the list of applications and services registered and allowed to authenticate with CAS. You may want to review this configuration by taking a look at the `servicesRegistry.conf` file.

# Run
That's it! You are now ready to fire up the server. The CAS web application should be available at `${server.name}/cas` where `${server.name}` should be the value you entered into the `cas.properties` file. 