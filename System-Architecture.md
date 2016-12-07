# Overview

# Architecture Diagram
Below is a diagram of the current system architecture:
![Architecture Diagram](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/documentation/imgs/338-archdiagram.png)
We use [Slack](https://slack.com/) as our front-end due to simplicity of use, allowing us to focus on the back-end and improving our query handling. When the SlackBot Listener receives a message, it makes a `POST` request to the API. The API uses our Query Router to process the message and queries Elasticsearch appropiately. The response is then parsed and returned to the SlackBot for display.

## ChrisJones API
The [ChrisJones API](https://github.com/kapil1garg/eecs338-chris-jones/blob/feature/flask-api/app.py) is a [Flask](http://flask.pocoo.org/) that effectively acts as a wrapper for [chrisjones.py](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/chrisjones.py). It allows end-users to make `POST` requests to our system, rather than needing to import all the files into their own projects. 

# Discussion