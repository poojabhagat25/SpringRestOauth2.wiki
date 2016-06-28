## **Securing Restful Web Services with Spring Security and OAuth2**

Oauth stands for Open Authentication.

**The flow of application :**    
Fetch request_token:    
`http://localhost:8080/SpringRestOauth2/oauth/token?grant_type=password&client_id=restapp&client_secret=restapp&username=beingjavaguys&password=spring@java`    

Response:        
`{`    
  `"access_token": "8b07b64b-f003-4aea-9776-e7676bafbae1",`    
  `"token_type": "bearer",`    
 ` "refresh_token": "10ff0676-c9b4-44ea-b622-30d2fef3b59a",    `    
  `"expires_in": 119    `    
`}`    