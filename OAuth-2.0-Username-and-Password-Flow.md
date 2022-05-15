## OAuth 2.0 Username and Password Flow

### Important points

* There is a absolute trust between two entities. Credentials are passed to the client and authorization server.
* No custom scopes and refresh token is issued.
* Experience Cloud sites don’t support the OAuth 2.0 username-password flow
* No mechanism to track users who have authorised / not authorised
* Token endpoint - /services/oauth2/token
* HTTP Method - POST
* username - Username
* password - Password accompanied with security token
* grant_type - Value must be 'password'
* client_id - Connected App's Client Id
* client_secret - Connected App's Client Secret


![image](https://user-images.githubusercontent.com/17089955/168467487-ef86725c-9fea-4a1c-9aaa-ed2542a476f9.png)
