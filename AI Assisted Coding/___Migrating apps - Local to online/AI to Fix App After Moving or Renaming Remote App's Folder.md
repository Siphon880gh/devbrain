Scenario: You moved a webroot for a subdomain or another domain to another path on the same server, but it's too coupled with your app logic (for example it does dependencies relatively going up) and server configuration (that's a given)

Prompt this:
- Adjust your folder name and path
- This is for nginx, adapt to apache if that's your server
- Adjust your zprofile and alias
```
I've moved vlai2 on the server to vlai/site-code-2026. Please adjust anything needed in the codebase or vhost or conf to keep the app running online. 

You will need to login to my server using SSH. The command to do so is saved at ~/.zprofile as `wi`.
```