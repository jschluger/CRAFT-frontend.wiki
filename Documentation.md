## Table of Contents:
1. [Running the System](#Running-the-System)
2. [Configuring the System](#Configuring-the-System)
3. [Endpoints](#Endpoints)
4. [System Description](#System-Description)

## Running the System

1. Install the required packages listed in [requirements.txt](https://github.com/jschluger/CRAFT-frontend/blob/master/requirements.txt). 
2. Start the server by running `$ python run.py` on the command line from the root directory of the project.

## Configuring the System
The server can be configured by modifying variables in [data.py](https://github.com/jschluger/CRAFT-frontend/blob/master/data.py). Your options are:
- `BACKEND` is the location of a server implementing the CRAFT-backend API, such as [the accompanying server for this project](https://github.com/jschluger/CRAFT-backend). You must set this address correctly for deployment.
- `k` is the default number of ranked conversations to display when front end is first loaded

The behavior of the flask application itself is configured in [`server/__init__.py`](https://github.com/jschluger/CRAFT-frontend/blob/master/server/__init__.py). Important configurations are:
- `app.config['DEBUG']` **must** be set to `False` before deploying the server. Set to `True` during development.

See other possible configurations for the flask application in [the official flask docs](https://flask.palletsprojects.com/en/1.1.x/api/). 

## Endpoints
### `/` - GET
* **Description**: The only endpoint, this handles all requests to the server
* **Intended Use**: To view the front end of the CRAFT derailment on reddit.com/r/changemyview demo project.
* **Parameters**: 
  * `k`: optional integer number of conversations to display. If `k` is not provided, will use the default value defined in [data.py](https://github.com/jschluger/CRAFT-frontend/blob/master/data.py)
  * `t`: optional integer UNIX time specifying which update to show results from. Will show results from the latest update which occurred before `t`. If `t` is not provided, show results from the most recent update.
* **Returns**: The HTML to display the front end website. 

## System Description
When the root page of this server is requested, this server...
1. Makes requests to the CRAFT-backend server.
2. Formats the data received from CRAFT-backend.
3. Renders a jinja2 template with this formatted data; see [the official jinja documentation](https://jinja.palletsprojects.com/en/2.10.x/) for more information.
4. Responds to the request with the appropriate html response.
