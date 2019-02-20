# MyMovieList - CSCI 152 Spring 2019 Project

#### Table of Contents
[1. Introduction](#1-introduction)\
[2. Description](#2-description)\
[3. Requirements](#3-requirements)\
[4. Diagrams](#4-diagrams)

## 1. Introduction
### 1.1 Purpose
MyMovieList is a web based social media platform that allows users to rate, review, and recommend movies to other users. It will also include discussion boards for users to post and discuss movies, actors, and news. This wiki will outline project requirements for development of this web site.

### 1.2 Scope
MyMovieList is an application for all users with a love for movies and an interest in sharing those films with their friends. Users will create an account, search for films using The Movie Database API, and score and review those films. Users will be able to recommend movies to their friends that they have not watched (e.g. have not been rated by that user), and discuss films on message boards designated for those movies.

### 1.3 Overview
This wiki is intended to cover the key aspects of this project's scope. Sections are broken down to better explain design, functionality, and software development tools used to build MyMovieList application. This wiki is intended for developers to break down priority features of this project.

## 2. Description
### 2.1 Components
There are four main components or MyMovieList: the client, server, database and The Movie Database API.

#### 2.1.1 The Client
The client, or front-end, will utilize HTML 5, CSS 3, and JavaScript to present a pleasant and interactive 
experience for the user. The Blade templating engine from the Laravel framework will also be used to develop some page views.

#### 2.1.2 The Server
The server is the in-between from the front-end and the database. The MySQL database is connected to the server and will provide information (users, posts) to the server which will then be pushed to the client/front-end for the user to see. The Laravel framework will assist in development of layouts, routing, controllers, etc. This project will utilize PHP.

#### 2.1.3 The Database
The database will be MySQL, and information will be requested from the database by PHP MySQL functions to request user data, store movie data, and store forum posts and information.

#### 2.1.4 The Movie Database API
The Movie Database API will be used to verify movie data and return critic scores, movie summaries, actor information, and MPAA ratings.

The API will return JSON data that would need to be parsed and made presentable on the front-end. Example of an API call will result in the following JSON:

```json
{
  "adult": false,
  "backdrop_path": "/lmZFxXgJE3vgrciwuDib0N8CfQo.jpg",
  "belongs_to_collection": {
    "id": 86311,
    "name": "The Avengers Collection",
    "poster_path": "/qJawKUQcIBha507UahUlX0keOT7.jpg",
    "backdrop_path": "/zuW6fOiusv4X9nnW3paHGfXcSll.jpg"
  },
  "budget": 300000000,
  "genres": [
    {
      "id": 12,
      "name": "Adventure"
    },
    {
      "id": 878,
      "name": "Science Fiction"
    },
    {
      "id": 28,
      "name": "Action"
    }
  ],
  "homepage": "http://marvel.com/movies/movie/223/avengers_infinity_war_part_1",
  "id": 299536,
  "imdb_id": "tt4154756",
  "original_language": "en",
  "original_title": "Avengers: Infinity War",
  "overview": "As the Avengers and their allies have continued to protect the world from threats too large for any one hero to handle, a new danger has emerged from the cosmic shadows: Thanos. A despot of intergalactic infamy, his goal is to collect all six Infinity Stones, artifacts of unimaginable power, and use them to inflict his twisted will on all of reality. Everything the Avengers have fought for has led up to this moment - the fate of Earth and existence itself has never been more uncertain.",
  "popularity": 155.869,
  "poster_path": "/7WsyChQLEftFiDOVTGkv3hFpyyt.jpg",
  "production_companies": [
    {
      "id": 420,
      "logo_path": "/hUzeosd33nzE5MCNsZxCGEKTXaQ.png",
      "name": "Marvel Studios",
      "origin_country": "US"
    }
  ],
  "production_countries": [
    {
      "iso_3166_1": "US",
      "name": "United States of America"
    }
  ],
  "release_date": "2018-04-25",
  "revenue": 2046239637,
  "runtime": 149,
  "spoken_languages": [
    {
      "iso_639_1": "en",
      "name": "English"
    }
  ],
  "status": "Released",
  "tagline": "An entire universe. Once and for all.",
  "title": "Avengers: Infinity War",
  "video": false,
  "vote_average": 8.3,
  "vote_count": 8430
}
```

## 3. Requirements
### 3.1 Functional Requirements

#### 3.1.1 Functional requirement 1
ID: FR1\
Title: User registration\
Description: If a user intends to use our social media site the user must register their information, which includes a username, password, and email address.\
Rationale: So that a user can register an account for the site.\
Dependencies: None

#### 3.1.2 Functional requirement 2
ID: FR2\
Title: User login\
Description: If they have registered on the website, the user logs in by providing their email and password.\
Rationale: So that the user can use the features of the website.\
Dependencies: FR1

#### 3.1.3 Functional requirement 3
ID: FR3\
Title: Reset password\
Description: If the user has forgotten their password, then they can request a password reset. A link allowing them to do so will be sent to their registered email address.\
Rationale: So that the user can change their password if they have forgotten it.\
Dependencies: FR1

#### 3.1.4 Functional requirement 4
ID: FR4\
Title: Add friend\
Description: The user can add other users on the website to their friends list.\
Rationale: So that the user can make use of features such as recommending movies, discussing movies, etc.\
Dependencies: FR2

#### 3.1.5 Functional requirement 5
ID: FR5\
Title: Search, add, and rate movie\
Description: User can search the movie they like through the movie database. User can add that movie to their list and rate that movie.\
Rationale: So that they will have a list of their movies and they have their own score of those movie\
Dependencies: FR2

#### 3.1.6 Functional requirement 6
ID: FR6\
Title: Recommend movies\
Description: User can add movies as recommendations to other users' unwatched list.\
Rationale: So that the user can recommend movies that they have watched and rated to other users.\
Dependencies: FR2, FR5

#### 3.1.7 Functional requirement 7
ID: FR7\
Title: View movie message boards\
Description: User can visit the message boards and read posts from other users.\
Rationale: So that the user can read and participate in the MyMovieList community.\
Dependencies: FR2

#### 3.1.8 Functional requirement 8
ID: FR8\
Title: Post in message boards\
Description: User can post their own posts on the message board for other users to see.\
Rationale: So that the user can communicate and discuss movie recommendations with friends and other users. This will include a WYSIWYG editor.\
Dependencies: FR2, FR7

#### 3.1.09 Functional Requirement 9

ID: FR9\
Title: Edit Message Board Posts\
Description: User can edit any post they’ve made on message boards and delete entries. Message board will indicate an edited or deleted post, so as not to break flow of conversation. This will include a WYSIWYG editor.\
Rationale: To give users more freedom over content they post on community boards.\
Dependencies: FR2, FR7, FR8

#### 3.1.10 Functional Requirement 10
ID: FR10\
Title: User to User Message Board Functionality\
Description: As users interact on the message board, users can view the home pages of other users through the message board icon. Additionally, users can friend each other from interacting with icons on the message board.\
Rationale: Encourage more user interaction and sharing of movie reviews.\
Dependencies: FR2, FR7, FR8

#### 3.1.11 Functional Requirement 11
ID: FR11\
Title: Message Board Favoriting, Post Upvoting/Downvoting\
Description: Users will be able to mark threads in discussion boards with a favorite, or ‘star’, indicating a recommended thread. Threads that are ‘star’d will have an indicator showing the number of stars given by other users, showing that the thread is liked by other users. User will also be able to upvote or downvote individual posts within a board discussion.\
Rationale: Encourage interaction in active threads.\
Dependencies: FR2, FR7, FR8

#### 3.1.12 Functional Requirement 12

ID: FR12\
Title: Review Filters\
Description: When viewing reviewed lists from home page or friends’ page the user will be able to sort review lists by their genre (action, drama, comedy, etc.). Additional filters will include actors and MPAA ratings.\
Rationale: To make it easier for users to find movie types they are interested in.\
Dependencies: FR 5

#### 3.1.13 Functional Requirement 13

ID: FR 13\
Title: Edit Reviews and Scores\
Description: A user who has submitted reviews and scores for movies will be able to edit the text of those reviews and modify their scores. A edit view will be available to users on their home page to edit reviews and scores.\
Rationale: To give users the chance to elaborate on their scores, edit spelling errors, and encourage users to re-review movies after further viewings.\
Dependencies: FR2, FR5

#### 3.1.14 Functional Requirement 14
ID: FR14\
Title: Profile Customization \
Description: Users can include different user icons, message board quotes, home page banner, and information information such as their date of birth and location (city, country). Users can also have privacy settings limiting who can view their profile information, as well as limit the number of recommended movies they can receive.\
Rationale: To give users more control over their private information and the ability to customize their home page.\
Dependencies: FR1, FR2

#### 3.1.15 Functional Requirement 15
ID: FR15\
Title: Recommended Movie Notification\
Description: When a user receives a recommendation from a friended user, there will appear a notification on the home page indicating that a new movie has been recommended. The user and movie will be highlighted for the user.\
Rationale: To encourage users to view and review movies that are being recommended to them.\
Dependencies: FR6

#### 3.1.16 Functional Requirement 16
ID: FR16\
Title: Notification that New Review has been Added\
Description: After a user has recommended a movie to a friend, once that friend has reviewed and scored that movie, a notification will arrive to the user indicated that the friended user has reviewed the movie. User will be given the review score and a link to the review.\
Rationale: To notify users when their recommendations are being reviewed. To encourage future recommendations between users.\
Dependencies: FR6

#### 3.1.17 Functional Requirement 17
ID: FR17\
Title: Private Chat Between Friends\
Description: A user can choose to invite one of their friends to chat with them privately. This would be similar to Facebook private chat, or discord chat.\
Rationale: To encourage interaction between friends.\
Dependencies: FR4

#### 3.1.18 Functional Requirement 18
ID: FR18\
Title: Message Board Organization\
Description: Movies and movie sub-genres will get their own distinguished discussion boards. There may also be other message boards such as an off-topic discussion board.\
Rationale: To provide dedicated areas to discuss specific movie topics\
Dependencies: FR2, FR7, FR8, FR9

### 3.2 Tools and Languages

* HTML5 + CSS3
* JavaScript
* JQuery
* MySQL
* PHP
* Laravel Framework
* Github
* The Movie Database Web API

## 4. Diagrams
### 4.1 Use Case Diagram

![UML Use Case](https://i.imgur.com/zvQMfTU.png)

### 4.2 Wireframe

<a href="https://i.imgur.com/LO1Jv5L.png"><img src="https://i.imgur.com/LO1Jv5L.png" title="source: imgur.com" /></a>
