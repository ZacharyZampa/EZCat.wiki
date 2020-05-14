# Table of Contents
* [Releases](https://github.com/CSE201-CAT/EZCat/wiki/Developer-Documentation#releases)
* [Development Setup Help](https://github.com/CSE201-CAT/EZCat/wiki/Developer-Documentation#development-setup-help)
* [Overall Description](https://github.com/CSE201-CAT/EZCat/wiki/Developer-Documentation#overall-description)
* [Features](https://github.com/CSE201-CAT/EZCat/wiki/Developer-Documentation#features)
* [Other Nonfunctional Requirements](https://github.com/CSE201-CAT/EZCat/wiki/Developer-Documentation#other-nonfunctional-requirements)


# Releases

The master branch contains the latest release code.
Thus far, there is only one major release. This is the Version 1.0 that was released in May 2020.
Tracking the next release can be done on the [Trello Board](https://trello.com/b/sXewy8Rt).

# Development Setup Help

Much of the development setup (such as getting JavaFX, JUnit, and MySQL) is taken care of by the Maven build script, but sometimes JavaFX still will not be recognized initially.
If you still need help setting up JavaFX please consult this guide: https://docs.google.com/presentation/d/1jpbJqcVdQSH7kz_RfrxE0QjOk7qXu_1mF3RC_xRVsw8/edit?usp=sharing

# Overall Description

The EZCat Application aims to make a movie catalogue that is easy to use and contains all of the important features users may desire.

Currently, the application has only been developed for a desktop app. This desktop app should be usable on any operating system that can run Java. Important to note is that the backend utilizes a cloud based database to store the movies and user information. This means that a browser or mobile based application is quite feasible.

## Organization of the Code

The code is organized in a simple way. There is a separate class for each view in the GUI; these classes are affixed with the suffix _Controller_. Each one contains methods that initialize the view to display the desired information based on the given. These view classes work together with their respective FXML layouts that describe the layout of the view. 

The views work together with data classes that assist with the management of the movie and user classes as these have lots of attributes to deal with. 

Lastly, the classes interface with the database through the DatabaseConnector Class. This is where the SQL statements that query the database reside. Due to this connection, the SQL queries are abstracted away behind methods. This eases the changing of a query without having to rewrite the method connections in every single class that utilizes it.

Here one can see the Class Diagram that shows the layout of the classes.

![Class Diagram](https://i.imgur.com/ocEBupk.png)

Here one can see the ER Diagram for the database. The database is designed to be normalized, ensuring that data integrity is sustained as the movie database and userbase grows.

![ER Diagram](https://i.imgur.com/nRccXfE.png)


## Processes

In this section, one can see the communication between objects and in between an object. 

![Sequence Diagram](https://i.imgur.com/EgLLxNY.png)

Perhaps the most important state chart is shown below, the process of adding / requesting to add a movie.

![State Chart: Adding a Movie](https://i.imgur.com/UbvoO0n.png)


# Features

This section describes the features of the EZCat Application. If the flow between features or within one is desired to be visualized, please consult the diagrams in the Overall Description Section.

1. View Profiles of users (including self)
     * Users should be able to see their own profile as well as others so they can see what other people comment about movies.
     * Priority - low
     * Source - customer
     * Actors - An end user or an assigned admin
1. See and Search for other users to be able to see their comments
     * To make the viewing of profiles easier, users should be able to search for other users
     * Priority - low
     * Source - customer
     * Actors - An end user or an assigned admin
1. Search for studios to see new movies and ratings for said movies
     * Users should be able to look for movies made by a studio.
     * Priority - high
     * Source - customer
     * Actors - An end user or an assigned admin
1. Request a movie to be taken down for various reasons
     * If a user feels that there is a need for a movie to be removed, the user should have a way to request this.
     * Priority - high
     * Source - customer
     * Actors - An end user requests, an assigned admin accepts or vetos
     * Nonfunctional Requirements
          * Removing a movie must ensure that they are removed in the ratings and comments page as well.
1. Log in / Create an Account
     * To ensure the quality of the Application all users must log in to be able to use the catalogue. 
     * Priority - high
     * Source - customer
     * Actors - An end user or an assigned admin
     * Nonfunctional Requirements
          * The following should be unlikely to be noticed by an average user, but is important to note.
          * A username shall be less than 100 characters or it will be truncated.
          * A password shall be less than 100 characters or it will be truncated.
1. Request a movie to be added
     * If a user desires a new movie to be added, the user should have a way to request this.
     * Priority - high
     * Source - customer
     * Actors - An end user requests, an assigned admin accepts or vetos
1. Request a movie to be edited
     * If a user feels that there is a need for a movie to be edited, the user should have a way to request this.
     * Priority - high
     * Source - customer
     * Actors - An end user requests, an assigned admin accepts or vetos
     * Nonfunctional Requirements
          * Editing a movie must ensure that they are updated in the ratings and comments page as well.
1. View movies in a certain genre
     * Users should be able to look for movies that fall in a certain genre.
     * Priority - high
     * Source - customer
     * Actors - An end user or an assigned admin
1. Bookmark movies / Add to a watchlist
     * To make it easier to look for one's favorite movies, users should have a way to save certain movies. 
     * Priority - medium
     * Source - customer
     * Actors - An end user or an assigned admin
1. View all movies created by a certain director
     * Users should be able to look for movies made by a certain director.
     * Priority - high
     * Source - customer
     * Actors - An end user or an assigned admin
1. Rate movies
     * Users should be able to rate a movie in order to help others determine if the movie is worth viewing.
     * Priority - medium
     * Source - customer
     * Actors - An end user or an assigned admin
1. Comment on movies
     * Users should be able to comment on a movie in order to help others determine if the movie is worth viewing, as well as to socialize.
     * Priority - medium
     * Source - customer
     * Actors - An end user or an assigned admin


# Other Nonfunctional Requirements

Any and all nonfunctional requirements are specified in the features that contain them.