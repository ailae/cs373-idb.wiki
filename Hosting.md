# Set up

* Create an account and login
* Create a droplet
  * Give it a name
  * Select the size you need
    * The size chosen was the following:
      * 512 MB/ 1 CPU
      * 20GB SSD DISK
      * 1TB Transfer
    * Choose a region
      * New York 2 was chosen
    * Choose Ubuntu
      * Version chosen is 14.04 x64
    * You want to enable backup for production
    * Enable VirtIO
    * Wait for the droplet to be created
* Connect the server to Digital Ocean
  * To log into the server using SSH
    * ssh root@SERVER_ID_ADDRESS
    * Log in with your password (Digital Ocean emails it to you then you can change it after logging in)
    * For first time log in update the server using:
      * sudo apt-get update
      * sudo apt-get upgrade
* Stop the SSH from timing out quickly (for development only)
  * cd /etc/ssh
  * sudo nano sshd_config
  * control + w, searching for "keepalive"
  * Add the following before the TCPKeepAlive yes:
    * ClientAliveInterval 30
    * ClientAliveCountMax 99999
* Making the Flask App on Digital Ocean
  * sudo apt-get install libapache2-mod-wsgi
  * sudo a2enmod wsgi
  * cd /var/www/
  * sudo mkdir FlaskApp
  * cd FlaskApp
  * sudo mkdir FlaskAppName
  * cd FlaskAppName
  * sudo mkdir static
  * sudo mkdir templates
  * sudo nano __init__.py

Paste the following code:
    
    from flask import Flask
    app = Flask(__name__) 
    @app.route('/') def homepage():
    return "Hi there, how are you doing? It’s a beautiful day, let’s go play outside"
    if __name__ == "__main__": app.run()

* After saving run the following commands
  * sudo apt-get update
  * sudo apt-get upgrade
  * sudo apt-get install python-pip
  * sudo pip install virtualenv
  * sudo virtualenv venv
  * source venv/bin/activate
  * sudo pip install Flask
  * sudo python __init__.py
  * sudo nano
* Set up the Flask configuration file
  * sudo nano /etc/apache2/sites-available/FlaskApp.conf

Paste the following code:
    
    <VirtualHost *:80>
        ServerName yourdomain.com
        ServerAdmin youremail@email.com
        WSGIScriptAlias / /var/www/FlaskApp/flaskapp.wsgi
        <Directory /var/www/FlaskApp/FlaskAppName/>
            Order allow,deny
            Allow from all
        </Director>
        ErrorLog ${APACHE_LOG_DIR}/error.log
        LogLevel warn
        CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>

* Enable the server
  * sudo a2ensite FlaskApp
  * service apache2 reload
* Configure the WSGI file
  * cd /var/www/FlaskApp
  * sudo nano flaskapp.wsgi

Paste the following code:
    
    #!/usr/bin/python
    import sys
    import logging
    logging.basicConfig(stream=sys.stderr)
    sys.path.insert(0,"/var/www/FlaskApp/")
    
    from FlaskApp import app as application
    application.secret_key = 'your secret key'

* After saving run the following command.
  * service apache2 restart


