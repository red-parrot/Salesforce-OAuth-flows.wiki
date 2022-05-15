## OAuth 2.0 User-Agent Flow

### Important points

* This flow is recommended when you build mobile or desktop application and your application can be distributed to anyone.
* Client secret not required.
* Refresh token is issued.
* No mechanism to track users who have authorised / not authorised
* Token endpoint - /services/oauth2/authorize
* HTTP Method - POST
* redirect_uri - Same uri as in the connected app
* grant_type - Value must be 'password'
* client_id - Connected App's Client Id
* client_secret - Connected App's Client Secret

![image](https://user-images.githubusercontent.com/17089955/168475960-af909b60-cd3d-4221-89b7-02345c0cfef9.png)
