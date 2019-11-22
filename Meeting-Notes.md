## October 11, 2019

### Attendees
Present:
* Daniel Vignoles
* Cody Chen
* Seyson Chen
* Xiaohong Zhu

Absent:
* Daouda Gueye

### Notes
* Finalized weekly meeting schedule
* Examined goals & vision for website
* Brainstormed javelin board
* Sketched wire frame first drafts
* Brainstormed User Stories

## October 17

### Attendees
* Xiaohong
* Daniel
* Cody
* Seyson
* Daouda

### Agenda
* More user stories (10 min everyone)
* Conversion of user stories -> issues (3/4 each)
* Wire Frames
* MVP? 
* Tests? Selenium 
* Boilerplate React setup
* Game State data structures
* Database? NosQl
* Brainstorm Chess variant "tweaks" to include

### Assignments

#### All
* Finish your user stories

 #### Daouda
* Chess.sj & chessboardjs
    - To what degree can we leverage these APIs?
    - How will they work / be useful in the context of chess **variants**
    - How do these implementations work at a high level?
    - Pros & Cons to using these libraries as project's base

#### Daniel
* MVP (Will organize user issues & create issues)
    - normal chess board
    - normal pieces
    - edit # starting positions 
    - edit # pieces
    - edit # move defintions
    - lobby (2 people)
    - update game state
    - User accounts
    - variant storage

#### Xiaohong
* Tech Stack
    - What database would be best?
    - AWS?
    - Express?

#### Seyson
* Figuring out how a simplistic chess game app could be created from scratch using ReactJS
* Hello World React App

#### Cody
* MVP Wireframes
* Investigate Game synchronization
    - web sockets, socket.io

## November 7th
* Losing chess as first variant
* Seyson & Daniel work on chess.js 
* Sockets API vs. AppSync. What's the difference? 
* Game of all knights? pass FEN of all knights
* Variant summary pages
* Timer
* user features : profiles, leaderboards
* add chat box to game page
* investigate custom node modules

## November 14th
Discussed:
* Isolating antichess code to make room for other variants
* Updating lobby backend
* Storing game info in DB
* Approaches to storing move history
* Research on lichess implementation

## November 21st

Todo: 
 * board setup customization - Seyson
 * user table + board replays
       - store game result in Database
 * leaderboards, ratings, & clock
 * refactoring + unit tests
 * e2e tests
   - multiplayer test
 * developer docs (wiki)

new issues: 

* Fixing up gameData #84

* clock #83

* rating system #85