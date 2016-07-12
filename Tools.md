# Spotipy with Spotify API

Spotipy is a Python API that makes it easy to interact with the Spotify API. This tool made it super easy for us to get going with their RESTful API instead of having to write all of the code to get that going. The Spotipy API is very easy to interface with and even does all of the OAuth for us, we just have to pass in a username, and then hardcode in the client id and client secret. For example, to get the user's saved track use the following code:

    import sys
    import spotipy
    import spotipy.util as util

    scope = 'user-library-read'
    username = sys.argv[1]
    token = util.prompt_for_user_token(username, scope, <client_id>, <client_secret>, <callback_url>)
    sp = spotipy.Spotify(auth=token)
    results = sp.current_user_saved_tracks()

Furthermore, Spotify Web API contains a very strong database with clear unique ID's for each song, album, artist, and playlist. We then used these unique ID's as our primary keys for Song, Album, and Artist models. This is essential because multiple songs, artists, and albums may have the same name.

# Spotify Play Button

The Spotify Play Button is an easy way for you to embed a Spotify media player into your web app. It works with any web page that supports the <iframe> tag. To add the Spotify Play Button simply add the following line of code to your web page where the URI is the URI of the song:

    <iframe src="https://embed.spotify.com/?uri=<uri>" width="300" height="380" frameborder="0" allowtransparency="true"></iframe>

For more information on the Spotify Play Button see Spotify's documentation [here](https://developer.spotify.com/technologies/widgets/spotify-play-button/).

# Digital Ocean

Digital Ocean is where we will be hosting our web app using a URL provided by Namecheap. Digital Ocean is a cloud infrastructure provider that spins up virtual servers for developers to deploy and scale web applications.

For instructions on how to set up the Digital Ocean server go to the [Hosting](https://github.com/ailae/cs373-idb/wiki/Hosting) section of this wiki.

# Apiary

Apiary is a tool that allows you to mock up an API without writing any code. You can use these blueprints in your app to see if they will work before you actually start writing the APIs. This tool gets you a good idea of how the API you designed out will work without committing to that design and allows for quick iteration. Apiary syncs up with GitHub so it made it super easy to get started. Every time we commit to the Apiary file the documentation gets updated.

For an example of using Apiary please see our documented API [here](https://github.com/ailae/cs373-idb/blob/master/apiary.apib).

# Bootstrap

Boostrap is an HTML, CSS, and JS framework for developing responsive, mobile projects on the web. It is a whole suite of tools for quick and easy front-end web development. This allows you to have a single code base for all screen sizes. Need to support the browser, an iPhone, and an iPad? No problem. 

# AngularJS

AngularJS extends HTML for your application to allow you to better create dynamic views in web-applications. AngularJS uses data binding and dependency injection which allows you to eliminate code you would normally have to write in HTML. AngularJS is open-source maintained by Google and many other individuals and corporations so it is normally up to date and there is a huge following. Chances are if you are having a problem with AngularJS that someone else has had that problem which makes it easy to find a solution. This makes it a great tool for building web-apps quickly.

# Flask

Flask is a micro web framework written in Python. This means that it does not require any tools or libraries to use, but instead offers extensions that can add application features. These extensions are updated regularly. Flask has a debugger, support for unit testing, RESTful request dispatching, and many more features. The following code snippet shows a web application that prints "Hello World!"

    from flask import Flask
    app = Flask(__name__)

    @app.route("/")
    def hello():
        return "Hello World!"

    if __name__ == "__main__":
        app.run()

# SQLAlchemy

SQLAlchemy is the open-source SQL toolkit and Object Relational Mapper for Python. This allows us to utilize the power of SQL in our web application with an easy to use API. It is built to be unobtrusive to your current Python models so that you can map your models to database tables without need for modifying your Python code. It is also meant to work with most DB-API drivers instead of having to write specific code whenever you want to switch drivers. For example to insert an entry into the DB you can use the following code:
    
    statement = user_table.insert(user_name='rick', password='parrot')
    statement.execute()

To see an example of how models would be set up using SQLAlchemy checkout out our [models](https://github.com/ailae/cs373-idb/blob/master/app/models.py).

# PostgreSQL

PostgreSQL is an object-relational database management system with emphasis on extensibility and standards-compliance. As a server database it functions to store data securely and allows web apps to retrieve that data for any sized request. 

# Slack

Slack is the perfect communication tool. Slack makes it easy to communicate with your team no matter the project. Easily set up new rooms where you can set the topic and invite teammates. You can create specific rooms for the backend team to talk about backend topics so that everyone knows where to go to get specific information and to keep the general chat from getting too bogged down. This allows for easy communication as everyone knows where to go to get certain information about the project. Slack also has great integration with GitHub and Travis CI which lead to a better development and communication experience.

To see and integrate the tools Slack has to offer simply go to https://slackdomainname.slack.com/apps and start searching. When you find a tool you want to integrate just hit configure and it will request permissions from that tool and it will ask what channels in Slack you want to integrate the tool with. In our case we created a #github channel and attached the GitHub integration to it. So every time someone on the team commits it will post in that channel with the commit message and a link to see the diff.

# GitHub

GitHub is a source control tool. It allows for developers to seamlessly work together on projects of any size. Never lose code again as your repository is saved on the cloud. Having to avoid working on the same file is a thing of the past as GitHub makes it easy to merge your code. GitHub is free for students which makes it the go to choice for universities. 

To commit and push your changes to the shared repository simply type the following commands into your terminal in the correct directory of your project:

    git add .
    git commit -m "Commit message."
    git push origin <branch name>

To update your local code with any changes your teammates have pushed up type the following commands into your terminal in that same directory:

    git pull

Github was incredibly useful for this project. It has great integration with Slack so it was easy for all group members to stay up to date with every push and every issue. All group members could easily work on the same repository and build the project without having to take turns using one PC or waiting on others to complete work to build off of.

# Namecheap

is an ICANN-accredited domain name registrar and web hosting company, based in Los Angeles, California. It claims to have over 3 million domain names under management. We used namecheap to buy a domain "sweetify.me". This domain was free for 1 year as we are using student accounts and a namecheap domain credit was part of the student educational pack offered by github. Setting up the DNS servers to point to Digital Ocean was rather easy as we just had to point the DNS lookup locations to Digital Ocean's name servers. 

DNS, or "Domain Name System", is a naming system that is used to convert a server's host name into an IP address. DNS is what binds a domain name to a web server that is hosting that domain's content. The instructions to link Digital Ocean and NameCheap are listed below:

1. Sign in to your Namecheap account and go to Manage Domains.

2. Select the domain name that you want to use with your Droplet.

3. Click on Transfer DNS to Webhost.

Transfer DNS to Webhost

4. Select Specify Custom DNS Servers.

5. Enter the following nameservers:

ns1.digitalocean.com
ns2.digitalocean.com
ns3.digitalocean.com
Enter DigitalOcean Nameservers

6. Click Save changes to apply your changes. Now you are ready to move on to connecting the domain with your Droplet in the DigitalOcean control panel. Check out the Conclusion section at the end of this article to read on what to do next.

# Scraper

To gather data on Billboard's top 100 songs per year, we used a chrome extension called Scraper. Scraper allows data tables to be easily converted into CSV files. We scraped the wikipedia pages for billboard's top 100 per year. Then we used a short python script to parse this data and populate our database.

# Last.fm API

The last.fm API allows users to get info on Albums, Artists, Charts, Geography, Tracks, Genre tags, and Users. We used the Last.fm API in conjunction with the Spotify Web API to look up the various genres for artists and songs in our database. Last.fm API is very thorough, so we ended up with a multitude of genres, many of which were only connected to 1 or 2 songs and many of which were duplicates, so we pared down the genre selection to 52 genres.

# Bootstrap and CSS

For the front end development, we used Bootstrap and CSS files to make sure the website looks good on all devices, including PC, mac, table, phone ,etc. as well as across web browsers such as google chrome, firefox, edge, and safari. To present our database properly across these many devices and browsers, we imported mobile responsive data tables scripts from datatables.net

# Unit Testing

We created robust unit tests to ensure that every model functions correctly. We had to implement both a setUp method to create a SQLite engine session for testing, as well as a tearDown method to purge the database before each test. Then we created 3 unit tests for each model: Artist, Year, Song, and Genre. Then we created unit tests to test the dictify functions for each model. The dictify functions return the data stored in the database as dictionary objects which can then be easily parsed through for data.

# Wikipedia

We used wikipedia heavily in this project. We scraped through the data tables in wikipedia pages for Billboard's top charts for each year from 1990 to 2015. We manually scraped data for the top album per year for each year from 1990 to 2015. We also used wikipedia to determine what genres were related to what other genres. Then from this list of related genres, we reduced the selections to only the 52 genres in our database.