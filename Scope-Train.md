# Scope Train
## Purpose
The purpose of this Scope train document is to nut out features and functionality we'd like to have for the initial build.

## Feature List
 - Micro service Registration
 - Modular Authentication
 - ACL style auth management
 - Header Routing
 - URI Routing
 - JWT.io auth management

## Feature Descriptions
### Micro service Registration
Micro services come and go, their api's change, how they interact changes. Long story short is that nothing about a micro service can be predicted, or more accurately pre-dictated.

Therefore, for the Auth Proxy to know how to route requests, a micro service needs to ping the Auth Proxy and let it know that it (a) exists and that it (b) has routes with ACL dependencies.

This probably looks something like a public key on the micro service to send encrypted hints about itself to the auth proxy.

### Modular Authentication && JWT.io
We don't want the Auth proxy to actually handle authentication requests, we just want it to handle the authentication state. This means that when a user is unauthenticated we send a notification to the front end, and it's up to the front end to call an appropriate authentication service. Once the authentication service has determined an authenticated user, it sets a header in the response which causes the Auth Proxy to set a token with information the auth service has asked it to keep.

It sets this data into a jwt.io token which is then required to be sent back for every following request.

### ACL Style auth management
When a micro service registers, it defines endpoints and the required token data needed to access the endpoint. This might be in the form of a single user or group that has access, or it might be be defining a role that has access. It may also register an ACL inheritance table to help delve into more advanced authentication methods.

### Header & URI routing
Just as it sounds, we'd like the auth proxy to know how to route requests with particular headers and uri's to particular authentications.