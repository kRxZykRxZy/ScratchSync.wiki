= ScratchClient Class =

The `ScratchClient` class is used to interact with Scratch's web platform. It allows for user login, profile fetching, forum interaction, and project management.

== Constructor ==
=== `__init__(client)` ===
Initializes the client and sets up a session for requests.

== Methods ==
=== `_login(username, password)` ===
Logs in to the Scratch website with the provided username and password.

* Parameters:
  * `username`: The Scratch username.
  * `password`: The Scratch password.

* Returns:
  * `True` if login is successful.
  * `False` if login fails.

=== `_get_csrf_token(html_content)` ===
Extracts the CSRF token from the login page HTML to be used for POST requests.

* Parameters:
  * `html_content`: The raw HTML content of the login page.

* Returns:
  * The CSRF token as a string.

=== `check_logged_in()` ===
Checks if the user is currently logged in by inspecting the session.

* Returns:
  * `True` if logged in.
  * `False` if not logged in.

=== `logout()` ===
Logs out the user by clearing the session cookies.

* Returns:
  * Logs out successfully and prints a message.

=== `get_user_profile(username)` ===
Fetches the public profile of a user by their username.

* Parameters:
  * `username`: The Scratch username of the user.

* Returns:
  * A JSON response with user profile data.

=== `get_forum_topics(category_id)` ===
Fetches the topics from a specific forum category.

* Parameters:
  * `category_id`: The ID of the forum category.

* Returns:
  * A JSON response containing the forum topics.

=== `post_forum_message(topic_id, message)` ===
Posts a message to a forum topic.

* Parameters:
  * `topic_id`: The ID of the forum topic.
  * `message`: The content of the message to be posted.

* Returns:
  * `True` if the message is posted successfully.
  * `False` if the message fails to post.

=== `get_user_messages(user_id)` ===
Fetches all messages sent by a specific user.

* Parameters:
  * `user_id`: The user ID of the Scratch user.

* Returns:
  * A JSON response containing the user's messages.

=== `get_user_forums_posts(user_id)` ===
Fetches all posts made by a user in the forum.

* Parameters:
  * `user_id`: The user ID of the Scratch user.

* Returns:
  * A JSON response containing the list of forum posts.

=== `delete_forum_message(message_id)` ===
Deletes a forum message by its ID.

* Parameters:
  * `message_id`: The ID of the forum message to delete.

* Returns:
  * `True` if the message is deleted successfully.
  * `False` if the message fails to delete.

=== `report_forum_topic(topic_id)` ===
Reports a forum topic for violating community guidelines.

* Parameters:
  * `topic_id`: The ID of the forum topic to report.

* Returns:
  * `True` if the topic is reported successfully.
  * `False` if the report fails.

=== `report_project(project_id)` ===
Reports a Scratch project for violating community guidelines.

* Parameters:
  * `project_id`: The ID of the project to report.

* Returns:
  * `True` if the project is reported successfully.
  * `False` if the report fails.

=== `change_signature(new_signature)` ===
Changes the user's signature.

* Parameters:
  * `new_signature`: The new signature content.

* Returns:
  * `True` if the signature is updated successfully.
  * `False` if the update fails.

=== `get_forum_post_count(user_id)` ===
Gets the total count of a user's forum posts.

* Parameters:
  * `user_id`: The user ID of the Scratch user.

* Returns:
  * The total count of forum posts.

=== `get_total_comment_count(user_id)` ===
Gets the total number of comments a user has made.

* Parameters:
  * `user_id`: The user ID of the Scratch user.

* Returns:
  * The total number of comments.

=== `get_followers_count(user_id)` ===
Gets the total number of followers a user has.

* Parameters:
  * `user_id`: The user ID of the Scratch user.

* Returns:
  * The total number of followers.

=== `get_following_count(user_id)` ===
Gets the total number of users a user is following.

* Parameters:
  * `user_id`: The user ID of the Scratch user.

* Returns:
  * The total number of users the user is following.

=== `get_project_count(user_id)` ===
Gets the total number of projects a user has.

* Parameters:
  * `user_id`: The user ID of the Scratch user.

* Returns:
  * The total number of projects.

=== `get_all_projects(user_id)` ===
Fetches a list of all the projects owned by the user.

* Parameters:
  * `user_id`: The user ID of the Scratch user.

* Returns:
  * A JSON response containing a list of the user's projects.

= ScratchProject Class =

The `ScratchProject` class is used to interact with a specific Scratch project.

== Constructor ==
=== `__init__(client, project_id)` ===
Initializes the `ScratchProject` with the client instance and the project ID.

* Parameters:
  * `client`: The `ScratchClient` instance.
  * `project_id`: The ID of the Scratch project.

== Methods ==
=== `get_stats()` ===
Gets the statistics for the project, including views, loves, and favorites.

* Returns:
  * A dictionary with keys "views", "loves", and "favorites".

=== `get_var(var_name)` ===
Fetches the value of a cloud variable for the project.

* Parameters:
  * `var_name`: The name of the cloud variable.

* Returns:
  * The value of the cloud variable.

=== `set_var(var_name, value)` ===
Sets the value of a cloud variable for the project.

* Parameters:
  * `var_name`: The name of the cloud variable.
  * `value`: The new value to set for the cloud variable.

* Returns:
  * None. Prints an error if setting the variable fails.

