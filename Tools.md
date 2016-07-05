# Spotipy with Spotify API

Spotipy is a Python API that makes it easy to interact with the Spotify API. This tool made it super easy for us to get going with their RESTful API instead of having to write all of the code to get that going. The Spotipy API is very easy to interface with and even does all of the OAuth for us, we just have to pass in a username, and then hardcode in the client id and client secret. For example:

    import sys
    import spotipy
    import spotipy.util as util

    scope = 'user-library-read'
    username = sys.argv[1]
    token = util.prompt_for_user_token(username, scope, <client_id>, <client_secret>, 'http://localhost:8888/callback')
    sp = spotipy.Spotify(auth=token)
    results = sp.current_user_saved_tracks()

# Digital Ocean

Digital Ocean is where we will be hosting our web app using a URL provided by Namecheap. Digital Ocean is a cloud infrastructure provider that spins up virtual servers for developers to deploy and scale web applications.

# Apiary

Apiary is a tool that allows you to mock up an API without writing any code. You can use these blueprints in your app to see if they will work before you actually start writing the APIs. This tool gets you a good idea of how the API you designed out will work without committing to that design and allows for quick iteration. Apiary syncs up with GitHub so it made it super easy to get started. Every time we commit to the Apiary file the documentation gets updated.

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



# PostgresSQL



# Slack

Slack is the perfect communication tool. Slack makes it easy to communicate with your team no matter the project. Easily set up new rooms where you can set the topic and invite teammates. You can create specific rooms for the backend team to talk about backend topics so that everyone knows where to go to get specific information and to keep the general chat from getting too bogged down. This allows for easy communication as everyone knows where to go to get certain information about the project. Slack also has great integration with GitHub and Travis CI which lead to a better development and communication experience.

# GitHub

GitHub is a source control tool. It allows for developers to seamlessly work together on projects of any size. Never lose code again as your repository is saved on the cloud. Having to avoid working on the same file is a thing of the past as GitHub makes it easy to merge your code. GitHub is free for students which makes it the go to choice for universities. 
