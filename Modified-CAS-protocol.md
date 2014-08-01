# Overview


## On authentication method

The `authn_method` parameter and element values defined here is an arbitrary String that has meaning only through out-of-band agreement between CAS server and CAS client libraries. In a particular CAS implementation, an `authn_method` of `strong_two_factor` might be supported and lead to a CAS login behavior of requiring login via a traditional username and password and via a one-time password token generated from a smart phone app, e.g.

Moreover, bear in mind that authentication methods can be specified via a variety of ways. In addition to the parameter opt-in approach, the software will also need support methods per relying party and per user via a particular attribute. These additional methods will not be discussed here nonetheless, as this document only
attempts to outline changes that impact the default CAS protocol. The [software architecture document]((https://github.com/Unicon/cas-mfa/wiki/Architecture-Overview)) will thoroughly go through different methods of specifying authentication methods.

# Requesting a particular Authentication Method on user login

CAS-using services can indicate a desired `authn_method` on their request that the user log in via CAS by adding an `authn_method` request parameter.

The `authn_method` request parameter is optional and if not present CAS server will treat the service in a "default authentication method" way.  

CAS-using services request that a user log in via CAS by redirecting or offering a hyperlink that takes users to the CAS server's login page providing certain request parameters to contextualize the request, including specifying what service the user is trying to log in to, as documented at http://www.jasig.org/cas/protocol , section 2.1.

This extension adds an additional parameter:

`authn_method` [OPTIONAL] - if the `authn_method` parameter is set to a value recognized by the CAS server, the CAS server will require the user to authenticate or to have authenticated in a way identified by the value of this parameter.  Any meaning and value to this is established through out-of-band agreement.  A concrete use case for this is `authn_method=strong_two_factor`, signaling the CAS server to require that the user authenticate using stronger-than-normal credentials.  If the `authn_method` parameter is set to a value not recognized by the CAS server, the CAS server will terminate the login experience with an error message.  Currently specified as a single-valued parameter; CAS server behavior when multiple values are provided is not currently defined.

Example: `https://server/cas/login?service=http%3A%2F%2Fwww.service.com&authn_method=strong_two_factor`

Note that the `authn_method` request parameter on login is merely a best-efforts attempt to give the user a better experience by advising that a particular `authn_method` will be required on ticket validation.  Malicious end-users might drop the suggested `authn_method` parameter from the CAS login URL or set it to an unexpected value.  Therefore CAS-using applications expecting a particular `authn_method` must also specify that `authn_method` on ticket validation or scrutinize the ticket validation response to verify that it meets expectations.  `authn_method` is analogous to `renew` in this respect.

# Requiring an authentication method on ticket validation

CAS-using services can indicate a required `authn_method` on ticket validation via an `authn_method` request parameter.  They ought to only require an `authn_method` on ticket validation identical to that they requested on CAS login so that users are not being directed to obtain service tickets using an unacceptable `authn_method` for the service.

The `authn_method` request parameter is optional and if not present CAS server will treat the ticket validation request in a "default authentication method" way.  

CAS-using services validate tickets by making `https://` requests specified in the CAS protocol in sections 2.4 (`/validate`), 2.5 (`/serviceValidate`), and 2.6 (`/proxyValidate`).

This extension adds an additional optional `authn_method` request parameter to all of those ways of validating tickets.

authn_method [OPTIONAL] - if the `authn_method` parameter is set to a value recognized by the CAS server, the CAS server will require that the ticket it is validating is backed by an authentication sufficient to fulfill the specified `authn_method`.  Any meaning and value to this is established through out-of-band agreement.  A concrete use case for this is `authn_method=strong_two_factor`, signaling the CAS server to require that the user authenticated using stronger-than-normal credentials.  If the `authn_method` parameter is set to a value not recognized by the CAS server, the CAS server will fail the ticket validation with an appropriate error.  If the `authn_method` parameter specifies requirements that the ticket being validated does not fulfill, the CAS server will fail the ticket validation with an appropriate error.  Currently specified as a single-valued parameter; CAS server behavior when multiple values are provided is not currently defined.

## Examples:

### /validate

`https://cas.example.org/cas/validate?service=http%3A%2F%2Fwww.example.org%2Fservice&ticket=ST-1856339-aA5Yuvrxzpv8Tau1cYQ7&authn_method=strong_two_factor`

On failure due to insufficient authentication method of the ticket being validated or due to an unrecognized authentication method parameter value on the validation request:

`no\<LF\>`

### /serviceValidate and /proxyValidate

`https://cas.example.org/cas/serviceValidate?service=http%3A%2F%2Fwww.example.org%2Fservice&ticket=ST-1856339-aA5Yuvrxzpv8Tau1cYQ7&authn_method=strong_two_factor
`

On failure due to unacceptable authentication method of the ticket being validated:

```xml
<cas:serviceResponse xmlns:cas="http://www.yale.edu/tp/cas">
 <cas:authenticationFailure code="UNACCEPTABLE_AUTHENTICATION_METHOD">
    Ticket ST-1856339-aA5Yuvrxzpv8Tau1cYQ7 did not fulfill the required authentication method [strong_two_factor].
  </cas:authenticationFailure>
</cas:serviceResponse>
```

On failure due to the `authn_method` parameter value on the validation request being unrecognized:

```xml
<cas:serviceResponse xmlns:cas="http://www.yale.edu/tp/cas">
 <cas:authenticationFailure code="UNRECOGNIZED_AUTHENTICATION_METHOD">
    This CAS server does not recognize the authentication method [strong_two_factor] specified on the validation request.
  </cas:authenticationFailure>
</cas:serviceResponse>
```


# Determining authentication method from ticket validation response

Providing the `authn_method` request parameter on the ticket validation request allows the CAS server to enforce the CAS client library's required authentication method.  This will likely be the simplest and best approach for most relying parties making use of this `authn_method` feature.

However, the CAS server is also enhanced to include an indication of the validated ticket's authentication method in the validation response so that applications relying upon CAS can make local decisions about behavior.  This might be useful in applications that behave differently based on authentication method.  

Example use case: an application that will accept pedestrian authentication for some panes but that will require a stronger `authn_method` for others: such an application might initially direct the user to log in via CAS and accept CAS login without specifying an authentication method but note what authentication method is indicated in the ticket validation to inform whether to require re-log-in with a stronger authentication method subsequently in the user session when the user reaches a pane justifying greater care.

CAS-using services validate tickets by making `https://` requests specified in the CAS protocol in sections 2.4 (`/validate`), 2.5 (`/serviceValidate`), and 2.6 (`/proxyValidate`).  `/validate` is not enhanced to indicate authentication method.  The others are enhanced as shown in these examples:


```xml
<cas:serviceResponse xmlns:cas="http://www.yale.edu/tp/cas">
 <cas:authenticationSuccess>
  <cas:user>username</cas:user>
  <cas:proxyGrantingTicket>PGTIOU-84678-8a9d...</cas:proxyGrantingTicket>
  <cas:authn_method>strong_two_factor</cas:authn_method>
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
      <cas:authn_method>google_account</cas:authn_method>
    </cas:authenticationSuccess> 
  </cas:serviceResponse>
```

```xml
  <cas:serviceResponse xmlns:cas="http://www.yale.edu/tp/cas">
    <cas:authenticationSuccess>
      <cas:user>username</cas:user>
      <cas:attributes>
        <cas:firstname>John</cas:firstname>
        <cas:lastname>Doe</cas:lastname>
        <cas:title>Mr.</cas:title>
        <cas:email>jdoe@example.org</cas:email>
        <cas:affiliation>staff</cas:affiliation>
        <cas:affiliation>faculty</cas:affiliation>
      <cas:authn_method>password</cas:authn_method>
      <cas:proxyGrantingTicket>PGTIOU-84678-8a9d...</cas:proxyGrantingTicket>
    </cas:authenticationSuccess>
  </cas:serviceResponse>
```

(Shown here is the optional CAS server enhancement to include user attributes in the `/serviceValidate` and `/proxyValidate` validation responses.)

## Multiple extraordinary authentication methods

In the case where the CAS server associates more than one extraordinary authentication method with a user's single sign-on session, all of the fulfilled authentication methods, in no paricular order, are included in the `<cas:authn_method>` element, whitespace-delimited.  As in

    <cas:authn_method> strong_two_factor retina_scan fingerprint rfid_card </cas:authn_method>

leading and trailing whitespace optionally appears in response.

However, no support is provided for an application specifying more than one required authentication method as the `authn_method` request parameter to `/login` *or to any validate call*.  If your application needs to enforce requiring multiple authentication methods, it will need to parse the validation response and enforce that locally (and providing a good user experience for fulfilling those multiple required extraordinary methods will take a little doing). 

## On Ranking Authentication Methods
As was briefly pointed out above, authentication methods can be specified via multiple sources. Methods provided by each source may overlap as there may be mutliple authentication methods specified at the same time during an authentication request. As such, a ranking algorrithm is required to determine the approriate method that will "win" the selection strategy. The details of the ranking engine will be discussed in the [project architecture overview](https://github.com/Unicon/cas-mfa/wiki/Architecture-Overview)