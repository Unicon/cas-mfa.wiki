# What is this project?

This is a project to develop free and open source compatibly licensed extensions for the current-generation CAS server product implementing
* support for authenticating using multiple authentication factors
* support for relying parties (CAS-using applications) understanding how strongly the user authenticated from the ticket validation response, and
* support for relying parties exerting authentication strength requirements.

Unicon is undertaking this project under contract for Evergreen State College as an outcome of a successful response to a lovely RFP requisitioning this software development and thoughtfully insisting that the work product be free and open source software. Subsequent efforts are sponsored by the Internet2 NSTIC Grant with the participation of University of Utah.

The intention is to develop a solution that can be adopted by current CAS adopters.

# Project Scope
* Extensions to CAS implementing CAS sever support for understanding how the user authenticated, tracking this in the single sign-on session, communicating it to relying parties, and honoring relying party constraints.  A relatively simple but extensible implementation of this.
* Support various way of specifying the required authentication method, via relying-party
parameter opt-in, via relying-party configuration inside the CAS configuration and via
particular principal attributes.
* A baseline integration with DuoSecurity's 2FA mechanism.

# Will this code merge into the Apereo CAS server product itself?

That's a possibility. Certainly we want to tee up the licensing alignment, the code quality, etc., so that that's a potential path forward.

Like the approach with `cas-addons`, the idea is to first make it feasible to try out and adopt these extensions as an add-on in addition to an Apereo CAS server implementation.  This is reminiscent of the `ClearPass` CAS extension before it hit the big time in gaining distribution with the Apereo (then, Jasig) CAS server product itself.

We're open to and encouraging of this project succeeding in terms of the code being adopted into CAS server, but we'll consider successful adoption as a CAS extension equally successful.

The point is to add value to eventually numerous CAS implementations through adoption of this functionality, regardless of how the extension is factored.


# How do I engage with and contribute to this?

Eventually, we should be able to accept Pull Requests, communicate via the Issue Tracker, document design via the Wiki, etc.

We intend to discuss this development effort publicly on the `cas-dev` email list.

Jim Vales is Unicon's project manager for this project.  You can contact him via [Unicon's contact form](http://www.unicon.net/contact).

