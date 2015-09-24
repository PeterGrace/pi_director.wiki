Birds eye view of steps:
1) Fork the project
2) clone a local copy of your repository (clone git@github.com:YOUR_USERNAME/YOUR_FORK.git
3) Createa Google OAUT 2.0 ID and enter credentials in production.ini and development.ini

![Example OAuth](http://i.imgur.com/2VsMYWA.png)
4) initialize_pi_director_db development.ini
5) pserve development
6) Navigate to http://your-server:port/api/v1/authorize/your-email@gmail.com
example: http://127.0.0.1:6543/api/v1/authorize/your-email.com
???) Profit