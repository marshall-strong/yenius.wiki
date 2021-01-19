# MVP List

Yenius, a Genius clone, is a web application that allows users to provide annotations and interpretation of songs and song lyrics.

## 1. Hosting on Heroku (Wed. Mar 4th, 1 day) >>> COMPLETED 2019-03-04

## 2. Authentication (Fri. Mar 6th, 2 days)

+ **Functionality**
  + The main button with logo should link to /
  + Has working demo login
  + Smooth, bug free navigation
+ **Before Login**
  + The /login page should not display a link to Log In. Same for /signup
  + Going to a random route /#/oweiniouewbrviuwebv should redirect or display a 404 page
  + Errors should display for both /signup and /login.
  + Errors should clear when moving between /signup and /login.
  + Can sign up a user
  + Can sign in as a user
  + Can log out a user
  + Can't sign up with the same username/email
  + Pressing enter after filling out the session form should use the form data, not the demo user
+ **After Login**
  + Should not be able to visit /login or /signup
  + Should be able to refresh the page and still be logged in
+ **Style**
  + The site should look exactly like the actual site
  + All relevant elements should have cursor: pointer on hover
  + When errors are displayed, most elements should not move around the page (particularly input boxes)
  + Remove Redux logger and all console.log()'s from production
+ **Seeds**
  + Adequate and appropriate seeds

## 3. Artists, Albums, Songs (Tue. Mar 10th, 2 days)

+ an artist has many albums
+ each album belongs to an artist, and has many songs
+ each song belongs to an album
+ homepage has a list of all Kanye albums
+ site has an artists index page that links to artist show pages
+ artist show pages contain index of artist's albums
+ site has an albums index page that links to album show pages
+ album show pages contain index of songs on album
+ site has a songs index page that links to song show pages
+ song show pages display song lyrics and metadata

## 4. Samples and Interpolations (Thu. Mar 12th, 2 days)

+ Song show pages list tracks that sample, are sampled by, interpolate, and are interpolated by the selected Song

## 5. Annotations (When time permits)

+ Logged in users can Annotate an Artist, Album, Song, or song Verse
+ The show page for an Artist, Album, or Song contains an "About" section
+ The Annotation with the most upvotes on an Artist, Album, or Song is used as the body of the "About" section
+ Mousing over a Verse on a song show page highlights the verse
+ Clicking on a Verse brings up the Verse's annotations in a sidebar

## 6. Comments (When time permits)

+ Logged in users can Comment on an Artist, Album, or Song
+ Users who are not logged in are redirected if they try to Comment

## 7. Upvotes (When time permits)

+ Logged in users can upvote or downvote Comments and Annotations
+ Users who are not logged in are redirected if they try to upvote
+ Each Upvotable item contains an upvote button, a downvote button, and the net upvote/downvote count
+ Users who have already upvoted cannot upvote again
+ Clicking an upvote/downvote button a second time removes the vote
+ If a user downvotes a comment they had previously upvoted, the upvote is removed and a downvote is added

## 8. Production README (When time permits)
