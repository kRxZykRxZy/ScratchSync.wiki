h1. ScratchClient and ScratchProject Python Code

This document provides an overview and usage guide for interacting with the Scratch website using the `ScratchClient` and `ScratchProject` classes. The code allows for logging into Scratch, fetching user profiles, posting to forums, working with projects, and managing cloud variables.

Start of by pip install ScratchSync

h2. Requirements

Ensure you have the following Python package installed:
* `requests` library

To install it, run:
pip install requests


h2. ScratchClient Class

The `ScratchClient` class is used for interacting with the Scratch website (scratch.mit.edu) via the web.
from ScratchSync import ScratchClient

h3. Methods Overview

* `__init__`: Initializes the ScratchClient object, creating a session for requests.
* `_login`: Logs in to Scratch with a username and password.
* `_get_csrf_token`: Extracts the CSRF token from the login page for security.
* `check_logged_in`: Verifies if the user is logged in.
* `logout`: Logs the user out by clearing session cookies.
* `get_user_profile`: Fetches a Scratch user profile.
* `get_forum_topics`: Fetches topics from a specific forum category.
* `post_forum_message`: Posts a message to a specific forum topic.
* `get_user_messages`: Gets messages from a specific user.
* `get_user_forums_posts`: Gets all forum posts made by a user.
* `report_forum_topic`: Reports a forum topic for violating the community guidelines.
* `report_project`: Reports a Scratch project for violating community guidelines.
* `change_signature`: Changes the user's signature.
* `get_forum_post_count`: Gets the total count of forum posts by a user.
* `get_total_comment_count`: Gets the total number of comments made by a user.
* `get_followers_count`: Gets the total number of followers a user has.
* `get_following_count`: Gets the total number of users a user is following.
* `get_project_count`: Gets the total number of projects a user has.
* `get_all_projects`: Fetches a list of all projects for a specific user.

h3. How to Use the ScratchClient Class

1. *Initialize the ScratchClient*:
client = ScratchClient()


2. *Login to Scratch*:
session = client._login('your_username', 'your_password')

4. *Get a User Profile*:
profile = client.get_user_profile('username')

5. *Post a Message on a Forum*:
if client.session: 
    client.post_forum_message("TOPIC ID", "This is a test message.") 
else: 
    print("You need to be logged in to post a message.")

6. *Logout*:
client.logout()

h2. ScratchProject Class
from ScratchSync import ScratchProject

The `ScratchProject` class provides methods for interacting with Scratch projects, such as fetching statistics and managing cloud variables.

h3. Methods Overview

* `__init__`: Initializes the ScratchProject object with a project ID.
* `get_stats`: Fetches statistics (views, loves, favorites) of a project.
* `get_var`: Fetches a cloud variable's value for a specific project.
* `set_var`: Sets a cloud variable's value for a specific project.

h3. How to Use the ScratchProject Class

1. *Create a ScratchProject Instance*:
project = ScratchProject(client, 123456789) # Replace with your project ID

2. *Get Project Stats*:
stats = project.get_stats() 
if stats: 
    print(f"Views: {stats['views']}, Loves: {stats['loves']}, Favorites: {stats['favorites']}") 
else: 
    print("Failed to fetch project stats.")

3. *Get a Cloud Variable*:
value = project.get_var('your_variable_name') 
if value is not None: 
    print(f"Variable value: {value}") 
else: 
    print("Failed to get variable.")

4. *Set a Cloud Variable*:
project.set_var('your_variable_name', 42) # Replace with your variable name and value
