The purpose of this java program is to manage the lifecycle of an oauth token.  

If an oauth token is not available, or it has expired, then a new oauth token will be requested.  In order to be able to use this program it is necessary to have the following:

* endpoint for retrieving security control information (idle timeout, session expiration and public client ID) 
* endpoint for creating a new oauth token
* credentials (user/password) for accessing these endpoints

Note that this implementation is tied to the target Adaptive ERP system, but provides the concepts for how the oauth token could be managed.

In the original implementation of this manager it was expected that a domainCode would be required for the target QAD Adaptive ERP system, but this is not used (should be removed).

