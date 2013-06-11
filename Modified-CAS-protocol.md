# Overview

## Vaporware

This wiki page documents intended protocol.  The software implementing these features does not yet fully exist.

## On LOA

The `loa` parameter and element defined here is an arbitrary String that has meaning only through out-of-band agreement between CAS server and CAS client libraries.  LOA stands for "level of assurance", but there's nothing here that requires any particular meaning of level-of-assurance in this context.  In a particular CAS implementation, `loa` might conceivably indicate something very rigorous and formal, or it might just indicate that the end-user authenticated using some particular means of authentication (via a one-time-password, e.g.).

# Requesting an LOA on user login

CAS-using services can indicate a desired `loa` on their request that the user log in via CAS by adding an `loa` request parameter.

The `loa` request parameter is optional and if not present CAS server will treat the service in a "default LOA" way.  

CAS-using services request that a user log in via CAS by redirecting or offering a hyperlink that takes users to the CAS server's login page providing certain request parameters to contextualize the request, including specifying what service the user is trying to log in to, as documented at http://www.jasig.org/cas/protocol , section 2.1.

This extension adds an additional parameter:

loa [OPTIONAL] - if the `loa` parameter is set to a value recognized by the CAS server, the CAS server will provide a user login experience identified by the value of this parameter.  Any meaning and value to this is established through out-of-band agreement.  A concrete use case for this is `loa=strong_two_factor`, signaling the CAS server to require that the user authenticate using stronger-than-normal credentials.  If the `loa` parameter is set to a value not recognized by the CAS server, the CAS server will terminate the login experience with an error message.  Currently specified as a single-valued parameter; CAS server behavior when multiple values are provided is not currently defined.

Example: `https://server/cas/login?service=http%3A%2F%2Fwww.service.com&loa=strong_two_factor`

Note that the `loa` request parameter on login is merely a best-efforts attempt to give the user a better experience by advising that a particular `loa` will be required on ticket validation.  Malicious end-users might drop the suggested `loa` parameter from the CAS login URL or set it to an unexpected value.  Therefore CAS-using applications expecting a particular `loa` must also specify that `loa` on ticket validation or scrutinize the ticket validation response to verify that it meets expectations.  `loa` is analogous to `renew` in this respect.

# Requiring LOA on ticket validation

CAS-using services can indicate a required `loa` on ticket validation via an `loa` request parameter.  They ought to only require an `loa` on ticket validation that they requested on CAS login so that users are not being directed to obtain service tickets at an insufficient `loa` for the service.

The `loa` request parameter is optional and if not present CAS server will treat the ticket validation request in a "default LOA" way.  

CAS-using services validate tickets by making `https://` requests specified in the CAS protocol in sections 2.4 (`/validate`), 2.5 (`/serviceValidate`), 2.6 (`/proxyValidate`), and 4.2 (`/samlValidate' , see https://github.com/Jasig/cas/blob/master/cas-server-protocol/3.0/cas_protocol_3_0.md ).

This extension adds an additional optional `loa` request parameter to all of those ways of validating tickets.

loa [OPTIONAL] - if the `loa` parameter is set to a value recognized by the CAS server, the CAS server will require that the ticket it is validating is backed by an authentication sufficient to fulfill the specified `loa`.  Any meaning and value to this is established through out-of-band agreement.  A concrete use case for this is `loa=strong_two_factor`, signaling the CAS server to require that the user authenticated using stronger-than-normal credentials.  If the `loa` parameter is set to a value not recognized by the CAS server, the CAS server will fail the ticket validation with an appropriate error.  If the `loa` parameter specifies requirements that the ticket being validated does not fulfill, the CAS server will fail the ticket validation with an appropriate error.  Currently specified as a single-valued parameter; CAS server behavior when multiple values are provided is not currently defined.

Examples:

`https://cas.example.org/cas/validate?service=http%3A%2F%2Fwww.example.org%2Fservice&ticket=ST-1856339-aA5Yuvrxzpv8Tau1cYQ7&loa=strong_two_factor`

On failure due to insufficient LOA of the ticket being validated or due to an unrecognized loa parameter value on the validation request:

`no\<LF\>`

`https://cas.example.org/cas/serviceValidate?service=http%3A%2F%2Fwww.example.org%2Fservice&ticket=ST-1856339-aA5Yuvrxzpv8Tau1cYQ7&loa=strong_two_factor
`

On failure due to insufficient LOA of the ticket being validated:

```xml
<cas:serviceResponse xmlns:cas="http://www.yale.edu/tp/cas">
 <cas:authenticationFailure code="INSUFFICIENT_LOA">
    Ticket ST-1856339-aA5Yuvrxzpv8Tau1cYQ7 did not fulfill the required loa [strong_two_factor].
  </cas:authenticationFailure>
</cas:serviceResponse>
```

On failure due to the loa parameter value on the validation request being unrecognized:

```xml
<cas:serviceResponse xmlns:cas="http://www.yale.edu/tp/cas">
 <cas:authenticationFailure code="UNRECOGNIZED_LOA">
    This CAS server does not recognize the loa [strong_two_factor] specified on the validation request.
  </cas:authenticationFailure>
</cas:serviceResponse>
```


```txt
POST /cas/samlValidate?loa=strong_two_factor
Host: cas.example.com
Content-Length: 491
Content-Type: text/xml 
```

```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/"http://schemas.xmlsoap.org/soap/envelope/>
  <SOAP-ENV:Header/>
  <SOAP-ENV:Body>
    <samlp:Request xmlns:samlphttp://xmlnssamlp="urn:oasis:names:tc:SAML:1.0:protocol" MajorVersion="1"
      MinorVersion="1" RequestID="_192.168.16.51.1024506224022"
      IssueInstant="2002-06-19T17:03:44.022Z">
      <samlp:AssertionArtifact>
        ST-1-u4hrm3td92cLxpCvrjylcas.example.com
      </samlp:AssertionArtifact>
    </samlp:Request>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```




# Determining LOA from ticket validation response

Providing the `loa` request parameter on the ticket validation request allows the CAS server to enforce the CAS client library's required LOA.  This will likely be the simplest and best approach for most relying parties making use of this `loa` feature.

However, the CAS server is also enhanced to include an indication of the validated ticket's LOA in the validation response so that applications relying upon CAS can make local decisions about behavior.  This might be useful in applications that behave differently based on LOA.  Example use case: an application that will accept pedestrian authentication for some panes but that will require a stronger `loa` for others: such an application might initially direct the user to log in via CAS and accept CAS login without specifying an LOA but note what LOA is indicated in the ticket validation to inform whether to require re-log-in at a stronger LOA subsequently in the user session when the user reaches a pane justifying greater care.

CAS-using services validate tickets by making `https://` requests specified in the CAS protocol in sections 2.4 (`/validate`), 2.5 (`/serviceValidate`), 2.6 (`/proxyValidate`), and 4.2 (`/samlValidate' , see https://github.com/Jasig/cas/blob/master/cas-server-protocol/3.0/cas_protocol_3_0.md ).  `/validate` is not enhanced to indicate LOA.  The others are enhanced as shown in these examples:


```xml
<cas:serviceResponse xmlns:cas="http://www.yale.edu/tp/cas">
 <cas:authenticationSuccess>
  <cas:user>username</cas:user>
  <cas:proxyGrantingTicket>PGTIOU-84678-8a9d...</cas:proxyGrantingTicket>
  <cas:levels-satisfied>
       <cas:level>strong_two_factor<cas:level>
  </cas:levels-satisfied>
 </cas:authenticationSuccess>
</cas:serviceResponse>
```

```xml
  <cas:serviceResponse xmlns:cas="http://www.yale.edu/tp/cas"> 
    <cas:authenticationSuccess>
      <cas:user>username</cas:user>
      <cas:proxyGrantingTicket>PGTIOU-84678-8a9d...</cas:proxyGrantingTicket>
      <cas:proxies>
        <cas:proxy>https://proxy2/pgtUrl</cas:proxy>
        <cas:proxy>https://proxy1/pgtUrl</cas:proxy>
      </cas:proxies>
      <cas:levels-satisfied>
       <cas:level>silver<cas:level>
      </cas:levels-satisfied>
    </cas:authenticationSuccess> 
  </cas:serviceResponse>
```

```xml

<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
  <SOAP-ENV:Header />
  <SOAP-ENV:Body>
    <Response xmlns="urn:oasis:names:tc:SAML:1.0:protocol" xmlns:saml="urn:oasis:names:tc:SAML:1.0:assertion"
    xmlns:samlp="urn:oasis:names:tc:SAML:1.0:protocol" xmlns:xsd="http://www.w3.org/2001/XMLSchema"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" IssueInstant="2008-12-10T14:12:14.817Z"
    MajorVersion="1" MinorVersion="1" Recipient="https://eiger.iad.vt.edu/dat/home.do"
    ResponseID="_5c94b5431c540365e5a70b2874b75996">
      <Status>
        <StatusCode Value="samlp:Success">
        </StatusCode>
      </Status>
      <Assertion xmlns="urn:oasis:names:tc:SAML:1.0:assertion" AssertionID="_e5c23ff7a3889e12fa01802a47331653"
      IssueInstant="2008-12-10T14:12:14.817Z" Issuer="localhost" MajorVersion="1"
      MinorVersion="1">
        <Conditions NotBefore="2008-12-10T14:12:14.817Z" NotOnOrAfter="2008-12-10T14:12:44.817Z">
          <AudienceRestrictionCondition>
            <Audience>
              https://some-service.example.com/app/
            </Audience>
          </AudienceRestrictionCondition>
        </Conditions>
        <AttributeStatement>
          <Subject>
            <NameIdentifier>johnq</NameIdentifier>
            <SubjectConfirmation>
              <ConfirmationMethod>
                urn:oasis:names:tc:SAML:1.0:cm:artifact
              </ConfirmationMethod>
            </SubjectConfirmation>
          </Subject>
          <Attribute AttributeName="uid" AttributeNamespace="http://www.ja-sig.org/products/cas/">
            <AttributeValue>12345</AttributeValue>
          </Attribute>
          <Attribute AttributeName="groupMembership" AttributeNamespace="http://www.ja-sig.org/products/cas/">
            <AttributeValue>
              uugid=middleware.staff,ou=Groups,dc=vt,dc=edu
            </AttributeValue>
          </Attribute>
          <Attribute AttributeName="eduPersonAffiliation" AttributeNamespace="http://www.ja-sig.org/products/cas/">
            <AttributeValue>staff</AttributeValue>
          </Attribute>
          <Attribute AttributeName="accountState" AttributeNamespace="http://www.ja-sig.org/products/cas/">
            <AttributeValue>ACTIVE</AttributeValue>
          </Attribute>
        </AttributeStatement>
        <AuthenticationStatement AuthenticationInstant="2008-12-10T14:12:14.741Z"
        AuthenticationMethod="urn:oasis:names:tc:SAML:1.0:am:password">
          <Subject>
            <NameIdentifier>johnq</NameIdentifier>
            <SubjectConfirmation>
              <ConfirmationMethod>
                urn:oasis:names:tc:SAML:1.0:cm:artifact
              </ConfirmationMethod>
            </SubjectConfirmation>
          </Subject>
        </AuthenticationStatement>
      </Assertion>
    </Response>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```