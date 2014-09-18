The purpose of this document is to describe the needed steps required for one to integrate CAS-MFA into an existing CAS Maven overlay. Note that this document and the codebase presented in this repository is _**only compatible with CAS 3.5.x**_

## JSON Service Registry
Configure your CAS Overlay to use the [JSON Service Registry](https://github.com/Unicon/cas-addons/wiki/Configuring-JSON-Service-Registry).

## Obtain the MFA Dependency
In your `pom.xml` file, include the following blocks:

```xml
<dependency>
    <groupId>net.unicon</groupId>
    <artifactId>cas-mfa-web</artifactId>
    <version>${cas-mfa.version}</version>
    <type>war</type>
</dependency>

<dependency>
    <groupId>net.unicon</groupId>
    <artifactId>cas-mfa-duo</artifactId>
    <version>${cas-mfa.version}</version>
    <scope>runtime</scope>
</dependency>
``` 

The `${cas-mfa.version}` can be determined by looking at [the appropriate version released in Maven Central repository](http://mvnrepository.com/artifact/net.unicon/cas-mfa).

**This document strictly applies to CAS MFA 1.0.0-M3.**

## Configure MFA Views
In `webapp/WEB-INF/classes/default_views.properties`, add the following views:

```properties
casMfaLoginView.(class)=org.springframework.web.servlet.view.JstlView
casMfaLoginView.url=/WEB-INF/view/jsp/default/ui/casMfaLoginView.jsp

casMfaUnrecognizedAuthnMethodErrorView.(class)=org.springframework.web.servlet.view.JstlView
casMfaUnrecognizedAuthnMethodErrorView.url=/WEB-INF/view/jsp/default/ui/casMfaUnrecognizedAuthnMethodErrorView.jsp

casUnknownPrincipalErrorView.(class)=org.springframework.web.servlet.view.JstlView
casUnknownPrincipalErrorView.url=/WEB-INF/view/jsp/default/ui/casUnknownPrincipalErrorView.jsp
```

## Configure MFA Context
In `webapp/WEB-INF`, create the file `mfaConfigContext.xml` with the following content:

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:p="http://www.springframework.org/schema/p"
       xmlns:tx="http://www.springframework.org/schema/tx"
       xmlns:sec="http://www.springframework.org/schema/security"
       xmlns:cas="http://unicon.net/schema/cas"
       xmlns:util="http://www.springframework.org/schema/util"
       xmlns:c="http://www.springframework.org/schema/c"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:task="http://www.springframework.org/schema/task"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.1.xsd
       http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-3.1.xsd
       http://www.springframework.org/schema/security http://www.springframework.org/schema/security/spring-security-3.1.xsd http://unicon.net/schema/cas
       http://unicon.net/schema/cas/cas-addons.xsd http://www.springframework.org/schema/task http://www.springframework.org/schema/task/spring-task.xsd http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
       http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd
       http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util-3.0.xsd">
	 
    <cas:default-authentication-support/>
    
    <aop:aspectj-autoproxy/>

    <bean id="mfaValidationWithoutProxySupportSpec"
          class="net.unicon.cas.mfa.MultiFactorAuthenticationProtocolValidationSpecification"
          c:validateProxyAuthenticationRequests="false"/>

    <bean id="mfaValidationWithProxySupportSpec"
          class="net.unicon.cas.mfa.MultiFactorAuthenticationProtocolValidationSpecification"
          c:validateProxyAuthenticationRequests="true"/>


    <bean id="validateInitialMfaRequestAction"
          class="net.unicon.cas.mfa.web.flow.ValidateInitialMultiFactorAuthenticationRequestAction"
          c:authSupport-ref="authenticationSupport"
          c:authenticationMethodRankingStrategy-ref="authenticationMethodRankingStrategy"/>

    <!-- Generate and chain multifactor credentials based on current authenticated credentials. -->
    <bean id="generateMfaCredentialsAction" class="net.unicon.cas.mfa.web.flow.GenerateMultiFactorCredentialsAction"
          p:authenticationSupport-ref="authenticationSupport"/>

    <!--  CAS instance responsible for creating the final authenticated principal. -->
    <bean id="mfaAwareCentralAuthenticationService"
          class="net.unicon.cas.mfa.MultiFactorAwareCentralAuthenticationService"
          p:ticketRegistry-ref="ticketRegistry"
          p:ticketGrantingTicketExpirationPolicy-ref="grantingTicketExpirationPolicy"
          p:ticketGrantingTicketUniqueTicketIdGenerator-ref="ticketGrantingTicketUniqueIdGenerator"
          p:centralAuthenticationServiceDelegate-ref="centralAuthenticationService"
          p:authenticationManager-ref="mfaAuthenticationManager"/>

    <bean id="mfaAuthenticationManager" parent="authenticationManager">
        <property name="authenticationMetaDataPopulators">
            <util:list>
                <bean class="net.unicon.cas.mfa.authentication.RememberAuthenticationMethodMetaDataPopulator"/>
            </util:list>
        </property>
    </bean>

    <bean id="abstractAuthenticationViaFormAction" abstract="true"
          class="net.unicon.cas.mfa.web.flow.AbstractMultiFactorAuthenticationViaFormAction"
          p:centralAuthenticationService-ref="centralAuthenticationService"
          p:multiFactorAuthenticationManager-ref="mfaAuthenticationManager"
          c:authenticationMethodRankingStrategy-ref="authenticationMethodRankingStrategy"
          c:authenticationMethodVerifier-ref="authenticationMethodVerifier"
          c:hostname="${server.prefix}"
          c:authenticationSupport-ref="authenticationSupport"
          c:multiFactorAuthenticationRequestResolver-ref="principalAttributeMfaRequestResolver" />

    <bean id="principalAttributeMfaRequestResolver"
          class="net.unicon.cas.mfa.authentication.principal.PrincipalAttributeMultiFactorAuthenticationRequestResolver"
          c:mfaMethodAttributeName="${mfa.method.userAttribute:authn_method}"
          c:mfaServiceFactory-ref="mfaServiceFactory"
          c:mfaRankingConfig-ref="supportedAuthenticationMethodsConfig"/>

    <bean id="authenticationMethodRankingStrategy" class="net.unicon.cas.mfa.authentication.OrderedMfaMethodRankingStrategy"
          c:mfaRankingConfig-ref="supportedAuthenticationMethodsConfig"/>

    <!--
      Initiating the the multifactor authentication sequence. Validates credentials and
      resolve principal, or authenticate and proceed to the second factor authentication flow.
    -->
    <bean id="initiatingAuthenticationViaFormAction" parent="abstractAuthenticationViaFormAction"
          class="net.unicon.cas.mfa.web.flow.InitiatingMultiFactorAuthenticationViaFormAction"
          c:wrapperAuthenticationAction-ref="authenticationViaFormAction"
          p:warnCookieGenerator-ref="warnCookieGenerator" />

    <bean id="principalMismatchExceptionHandler"
          class="net.unicon.cas.mfa.web.flow.ConfigurableSpringWebflowExceptionHandler"
          c:exceptionClass="net.unicon.cas.mfa.authentication.principal.UnknownPrincipalMatchException"
          c:state="unknownPrincipalError"/>

    <bean id="mfaLoginViewPrincipalGreeter"
          class="net.unicon.cas.mfa.web.flow.view.MultifactorLoginViewPrincipalAttributeGreeter"
          c:greetingAttrName="${screen.mfa.greeting.userAttribute:cn}"/>

    <bean id="checkHostnameServiceInContextAction"
          class="net.unicon.cas.mfa.web.CheckHostnameInContextAction"
          c:hostname="${server.prefix}" />

</beans>
```

## Wire MFA Context into CAS
In your `cas-servlet.xml`, add the following changes:

## Import MFA Context
```xml
<import resource="mfaConfigContext.xml"/>
```

## Change Validator Beans

```xml
  <bean id="proxyValidateController" class="net.unicon.cas.mfa.web.MultiFactorServiceValidateController"
        p:centralAuthenticationService-ref="mfaAwareCentralAuthenticationService"
        p:proxyHandler-ref="proxy20Handler"
        p:validationSpecificationClass-ref="mfaValidationWithProxySupportSpec"
        p:argumentExtractor-ref="casArgumentExtractor"/>

  <bean id="serviceValidateController" class="net.unicon.cas.mfa.web.MultiFactorServiceValidateController"
        p:validationSpecificationClass-ref="mfaValidationWithoutProxySupportSpec"
        p:centralAuthenticationService-ref="mfaAwareCentralAuthenticationService"
        p:proxyHandler-ref="proxy20Handler"
        p:argumentExtractor-ref="casArgumentExtractor"/>

  <bean id="samlValidateController" parent="serviceValidateController"
          p:argumentExtractor-ref="samlArgumentExtractor"
          p:successView="casSamlServiceSuccessView"
          p:failureView="casSamlServiceFailureView"/>
```

## Add MFA Argument Extractors
Modify your `webapp/WEB-INF/Spring-configuration/argumentExtractorsConfiguration.xml` file as such:

```xml
    <bean id="baseArgumentExtractor"
          p:httpClient-ref="noRedirectHttpClient"
          p:disableSingleSignOut="${slo.callbacks.disabled:false}"
          abstract="true"/>

    <bean id="casArgumentExtractor"
          class="org.jasig.cas.web.support.CasArgumentExtractor"
          parent="baseArgumentExtractor"/>

    <bean id="samlArgumentExtractor" class="org.jasig.cas.web.support.SamlArgumentExtractor"
          parent="baseArgumentExtractor"/>

    <bean id="authenticationMethodVerifier" class="net.unicon.cas.mfa.web.support.DefaultAuthenticationMethodVerifier"
          c:supportedAuthenticationMethods-ref="supportedAuthenticationMethodsConfig"/>

    <bean id="mfaArgumentExtractor" abstract="true"
          class="net.unicon.cas.mfa.web.support.AbstractMultiFactorAuthenticationArgumentExtractor"
          c:supportedProtocols-ref="supportedProtocolsForMultifactorAuthentication"
          c:mfaWebApplicationServiceFactory-ref="mfaServiceFactory"
          c:authenticationMethodVerifier-ref="authenticationMethodVerifier" />

    <util:set id="supportedProtocolsForMultifactorAuthentication">
        <ref bean="casArgumentExtractor"/>
        <ref bean="samlArgumentExtractor"/>
    </util:set>

    <bean id="mfaServiceFactory" class="net.unicon.cas.mfa.web.support.DefaultMfaWebApplicationServiceFactory"
          c:httpClient-ref="noRedirectHttpClient"
          c:disableSingleSignOut="${slo.callbacks.disabled:true}"/>

    <bean id="requestParamMfaArgumentExtractor" parent="mfaArgumentExtractor"
          class="net.unicon.cas.mfa.web.support.RequestParameterMultiFactorAuthenticationArgumentExtractor"/>

    <bean id="registeredServiceAttributeMfaArgumentExtractor" parent="mfaArgumentExtractor"
          class="net.unicon.cas.mfa.web.support.RegisteredServiceAttributeMultiFactorAuthenticationArgumentExtractor"
          c:servicesManager-ref="servicesManager" />

    <util:set id="mfaArgumentExtractors">
        <ref bean="registeredServiceAttributeMfaArgumentExtractor"/>
        <ref bean="requestParamMfaArgumentExtractor"/>
    </util:set>

    <bean id="mfaRequestsCollectingArgumentExtractor"
          class="net.unicon.cas.mfa.web.support.MultiFactorAuthenticationRequestsCollectingArgumentExtractor"
          c:mfaArgumentExstractors-ref="mfaArgumentExtractors"
          c:mfaRankingConfig-ref="supportedAuthenticationMethodsConfig"/>

    <util:list id="argumentExtractors">
        <ref bean="mfaRequestsCollectingArgumentExtractor"/>
        <ref bean="casArgumentExtractor"/>
        <ref bean="samlArgumentExtractor"/>
    </util:list>

    <util:map id="supportedAuthenticationMethodsConfig" />
```

Note that your CAS overlay may not have this file in place. If so, you'll need to create one at the given path and copy the above contents in.

## Configure ID Generators
In `webapp/WEB-INF/Spring-configuration/uniqueIdGenerators.xml`, configure the following:

```xml
	<util:map id="uniqueIdGeneratorsMap">
		<entry
			key="org.jasig.cas.authentication.principal.SimpleWebApplicationServiceImpl"
			value-ref="serviceTicketUniqueIdGenerator" />
        <entry
            key="net.unicon.cas.mfa.web.support.DefaultMultiFactorAuthenticationSupportingWebApplicationService"
            value-ref="serviceTicketUniqueIdGenerator" />
        <entry
            key="org.jasig.cas.support.openid.authentication.principal.OpenIdService"
            value-ref="serviceTicketUniqueIdGenerator" />
		<entry
			key="org.jasig.cas.authentication.principal.SamlService"
			value-ref="samlServiceTicketUniqueIdGenerator" />
		<entry
			key="org.jasig.cas.authentication.principal.GoogleAccountsService"
			value-ref="serviceTicketUniqueIdGenerator" />
	</util:map>
```

Note that your CAS overlay may not have this file in place. If so, you'll need to obtain the original file from the CAS distribution for the appropriate CAS version, and place the file at the specified path.

## Configure Main Login Webflow
In your `login-webflow.xml` file, adjust the following configuration:

```xml
<!-- This should be placed at the beginning of the file -->    
<action-state id="mfaTicketGrantingTicketExistsCheck">
    <evaluate expression="validateInitialMfaRequestAction" />
    <transition on="mfa_duo_two_factor" to="mfa_duo_two_factor" />
    <transition on="requireTgt" to="ticketGrantingTicketExistsCheck" />
</action-state>

...

<decision-state id="serviceCheck">
    <on-entry>
        <evaluate expression="checkHostnameServiceInContextAction" />
    </on-entry>
    <if test="flowScope.service != null" then="generateServiceTicket" else="viewGenericLoginSuccess" />
</decision-state>

...
<end-state id="viewMfaUnrecognizedAuthnMethodErrorView" view="casMfaUnrecognizedAuthnMethodErrorView" />

<end-state id="viewUnknownPrincipalErrorView" view="casUnknownPrincipalErrorView" />
          
<global-transitions>
    <!-- CAS-1023 This one is simple - redirects to a login page (same as renew) when 'ssoEnabled' flag is unchecked
         instead of showing an intermediate unauthorized view with a link to login page -->
    <transition to="viewLoginForm" on-exception="org.jasig.cas.services.UnauthorizedSsoServiceException"/>
    <transition to="viewServiceErrorView" on-exception="org.springframework.webflow.execution.repository.NoSuchFlowExecutionException" />
    <transition to="viewServiceErrorView" on-exception="org.jasig.cas.services.UnauthorizedServiceException" />
    <transition to="ticketGrantingTicketExistsCheck" on-exception="net.unicon.cas.mfa.web.flow.NoAuthenticationContextAvailable" />
    <transition to="viewMfaUnrecognizedAuthnMethodErrorView" on-exception="net.unicon.cas.mfa.web.support.UnrecognizedAuthenticationMethodException" />
    
</global-transitions>
```

## Configure Loading of MFA Subflows
In your `web.xml`, adjust the following bit:

```xml
  <servlet>
    <servlet-name>cas</servlet-name>
    <servlet-class>
      org.jasig.cas.web.init.SafeDispatcherServlet
    </servlet-class>
    <init-param>
      <param-name>publishContext</param-name>
      <param-value>false</param-value>
    </init-param>
    <init-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>
            /WEB-INF/cas-servlet.xml
            /WEB-INF/subflows/*_servlet.xml
        </param-value>
    </init-param>
    <load-on-startup>1</load-on-startup>
  </servlet>
```

### Configure MFA Properties
In your `cas.properties`, configure the following:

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
```

## Duo Security Integration

### Obtain the Duo Dependency
In your `pom.xml` file, include the following blocks:

```xml
<dependency>
    <groupId>net.unicon</groupId>
    <artifactId>cas-mfa-duo</artifactId>
    <version>${cas-mfa.version}</version>
    <scope>runtime</scope>
</dependency>
``` 

### Configure Duo Views
In `webapp/WEB-INF/classes/default_views.properties`, add the following views:

```properties
### Duo Two-Factor Authentication
casDuoLoginView.(class)=org.springframework.web.servlet.view.JstlView
casDuoLoginView.url=/WEB-INF/view/jsp/default/ui/casDuoLoginView.jsp
```

### Add Duo Javascript Files
In `webapp/js/duo`, add the Duo Javascript files, which [can be obtained from here](https://github.com/Unicon/cas-mfa/tree/master/webapp-overlay-example/src/main/webapp/js/duo).

### Add Duo JSP Files
In `webapp/WEB-INF/view/jsp/default/ui/`, create the `casDuoLoginView.jsp` which [can be obtained from here](https://github.com/Unicon/cas-mfa/blob/master/webapp-overlay-example/src/main/webapp/WEB-INF/view/jsp/default/ui/casDuoLoginView.jsp).

### Add Duo MFA Subflow
In `webapp/WEB-INF/subflows`, add the Duo subflow files, hich [can be obtained from here](https://github.com/Unicon/cas-mfa/tree/master/webapp-overlay-example/src/main/webapp/WEB-INF/subflows).
 
### Wire Duo MFA Subflow

```xml
  <webflow:flow-registry id="flowRegistry" flow-builder-services="builder">
    <webflow:flow-location path="/WEB-INF/login-webflow.xml" id="login"/>
    <webflow:flow-location path="/WEB-INF/subflows/mfa_duo_two_factor_webflow.xml" id="mfa_duo_two_factor"/>
  </webflow:flow-registry>
```

### Add Duo Authentication Method
Modify your `webapp/WEB-INF/Spring-configuration/argumentExtractorsConfiguration.xml` file as such:

```xml
    <util:map id="supportedAuthenticationMethodsConfig">
		<entry key="duo_two_factor" value="1"/>
    </util:map>
```

### Configure Login Webflow for Duo
In your `login-webflow.xml` file, adjust the following configuration:

```xml

...
<action-state id="realSubmit">
    <evaluate expression="initiatingAuthenticationViaFormAction.submit(flowRequestContext,
                          flowScope.credentials, messageContext, flowScope.credentials.username)" />
    <transition on="warn" to="warn" />
    <transition on="success" to="sendTicketGrantingTicket" />
    <transition on="mfa_duo_two_factor" to="mfa_duo_two_factor" />
	...

...

<subflow-state id="mfa_parent_abstract_subflow" subflow="mfaParentAbstractWebflow">
    <on-entry>
        <evaluate expression="generateMfaCredentialsAction.createCredentials(flowRequestContext, credentials, credentials.username)"/>
    </on-entry>
    
    <input name="mfaCredentials" value="flowScope.mfaCredentials" required="true"
           type="net.unicon.cas.mfa.authentication.principal.MultiFactorCredentials" />
    <input name="mfaService" value="flowScope.service" required="true"
           type="net.unicon.cas.mfa.web.support.MultiFactorAuthenticationSupportingWebApplicationService" />
                   
    <transition on="mfaSuccess" to="sendTicketGrantingTicket" />
    <transition on="unknownPrincipalError" to="viewUnknownPrincipalErrorView" />
    <transition on="mfaUnrecognizedAuthnMethodError" to="viewMfaUnrecognizedAuthnMethodErrorView"/>
</subflow-state>

<subflow-state id="mfa_duo_two_factor" subflow="mfa_duo_two_factor" parent="#mfa_parent_abstract_subflow" />

```

### Configure Duo Properties
In your `cas.properties`, configure the following:

```properties
#Duo security 2fa authentication provider
duo.api.host=
duo.integration.key=
duo.secret.key=
duo.application.key=
```