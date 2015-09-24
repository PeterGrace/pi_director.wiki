Birds eye view of steps:
* Fork the project
* clone a local copy of your repository 

```clone git@github.com:YOUR_USERNAME/YOUR_FORK.git```
* Create a Google OAUT 2.0 ID and enter credentials in production.ini and development.ini

![Example OAuth](http://i.imgur.com/2VsMYWA.png)
[Troubleshooting Google OAuth](http://stackoverflow.com/questions/22595174/google-oauth-the-redirect-uri-in-the-request-did-not-match-a-registered-redirec)
* initialize_pi_director_db development.ini
* pserve development
* Navigate to http://your-server:port/api/v1/authorize/your-email@gmail.com
* Navigate to http://127.0.0.1:6543

???) Profit