_This is a living document containing daily gammon app team's current priorities as well as release notes for previous releases. Future roadmap last updated 30. December 2022._

# Future

The following is a summary of the team's backlog for the next few months. Some completed items are included to provide the context and progress of the work.

The order of the items here is purely random and has nothing to do with prioritization.
Depending on who joins the team, the points will be worked off as the mood takes us. Just remember to have fun. 
(Scroll to [Release Notes](https://github.com/hape42/dailygammon/wiki/Roadmap#release-notes))

## readme
The complete readme text ([https://github.com/hape42/dailygammon](https://github.com/hape42/dailygammon)) would have to be rewritten when the first people participate in the project. As of today (13. November 2022), everything is described from my personal point of view. This is no longer correct, if it has become a community project.

## active matches / active tournaments / Finished matches / tournament wins
These are actually just tables that are relatively easy to implement. The most difficult part will be the parsing of the html page.  This could look similar to TopPage or GameLounge.
On top 4 buttons active matches / active tournaments / Finished matches / tournament wins.
Below that the context dependent filter possibilities.

`Work in progress. Will very likely be delivered to the release 1.45`

## Code revision
The code was originally developed by one person. It was never originally intended that others would need to understand the code. Much of it has grown over time and has become far too large and confusing. The code needs to be reworked class by class and method by method. 

## review matches
A method has to be developed how to navigate through a match without playing.
Surely you can use some of "playMatch".

It is not yet clear how to get into the review mode in the app.  If someone has an idea, please send me a message.

## tournament draw sheet
Wherever a tournament name appears, the name should be a button that leads to the tournament tree.

The draw sheet with all its brackets can certainly be represented visually beautiful. The challenge will be here again the parsing of the html page.

`Work in progress. Will very likely be delivered to the release 1.45`

## More Boards
The currently released version is fixed to 4 possible boards. The board selection must be restructured so that any number of boards can be displayed and selected. New boards must be easy to integrate into the app.

`Work in progress. Will very likely be delivered to the release 1.45`

## Chat Problems 
There are always problems that are somehow related to the chat . It is very difficult to find the right place to fix the chat issues effectively. Before that, the code must be restructured and divided into smaller classes. This is a job that only an expert or someone with a lot of experience can do. 

## replace deprecated methods and warnings
very many warnings (>100) have to be processed

Particularly, the app would feel much more intuitive (and dare I write "snazzier"?) if we could replace the synchronous network calls to DG with asynchronous ones and a good waiting animation. All these are marked as warnings but probably hard to fix...

## Rating Chart
the current graphics library is outdated. A more modern library with zoom options and a more elegant display would be great.

## Improve Chat
It would be great if I could select text blocks or phrases in the chat window. This would speed up the game enormously and save typing the same standard phrases over and over again.

## Chat history
Could you implement a chat history? Something like WhatsApp? Where then automatically always my conversations from games and messages with a player are stored.

## iOS notifications
>Would be great to have iOS notifications when it's my turn to move/invited to a new game in the future if possible.

To do this, the app must continuously connect to the dailygammon server at all times and check if there is a match to play. This costs data volume and battery. In addition, apple does not display the badge (the red number on the app icon) 100% correctly. It is an interesting issue for the developer. Maybe that's why I'll tackle it in the near future.

`Work in progress. Will very likely be delivered to the release 1.45`

## Trying out different moves requires roundtrips to DG 
Trying out different moves before submitting one is very tedious - undoing a move will cause a server roundtrip, which takes a few seconds. This makes playing different moves, seeing how the position looks, undoing them, slower and less enjoyable as it should be.

## Add "final comment" before leaving a match and show it the next time I continue it
Probably also a big one as it requires some persistance of match comments:

In some matches you submit your final move, get the alert that allows you to send a chat message. It would be great to have a functionality in thi alert that allows me to write down a personal note like "don't forget to double when this match continues". The next time I enter this match, this note is shown, e.g. in another alert, so I remember what I wanted to do.

## PlayMatch.m
Playmatch and iphonePlaymatch should be merged.

Very likely, you can also outsource many methods.

This is from the early days of the project. In the initial phase, the focus was only on the iPad. This was then copied and tried to adapt to the iphone.

This resulted in two 2500 line monsters. This must be urgently cleaned up and decluttered.

But here is to proceed with much caution, these are the central functions of the app

The chats should sometime be a separate module (class / method), but the complexity of the 2500 line monster has always deterred me.

# Release Notes

* v1.4.5
   * Faster load times: We have made significant enhancements to the load time of DailyGammon's top page. You should notice a significant improvement in the speed at which the page loads.
   * Refresh Button on TopPage: Once you've pressed the refresh button on the top page, the app will now automatically request the newest information every 60 seconds. Simply keep the app open, and you'll always receive the newest changes.
   * Notifications and badge count when the app goes into the background: you will receive standard iOS notifications whenever an opponent makes a move in one of your matches.
   * New board schemes: We have added four new board schemes – Steampunk, Sea, Traditional and Spring – as well as an improved metal board. These new designs add some variety and excitement to your gameplay experience.
   * New "lists" button: We have added a new "lists" button in the top menu, which provides easy access to a variety of lists that can help you keep track of your matches and tournaments. Here's what's included:
     * Active matches: Lists all of your active matches, with the option to see the current tournament bracket and a review that lists the moves of a match.
     * Active tournaments: Lists all of your active tournaments, even ones where there is no active match, with the option to see the tournament bracket and your active match.
     * Finished matches: Lists all of your finished matches, including a review and the ability to export to a file for analysis.
     * Tournament wins: Shows all tournaments you have ever won, including the date and time of your victory.
     The tournament bracket is a new UI that graphically shows the progress of a tournament. It offers the option to scroll to your most recent match ("find me").
   * Bug fixes
   * Info that the new "Double Repeat" feature is not yet supported.

Limitations: when reviewing a match you cannot yet click on a move to see the board after that move; clicking on the active game in active tournaments is not yet implemented.

* v1.4.4

  Major restructuring of much of the app's internal workings that you won't notice.

  New Features: 
 
  Overall, you can now customize the look of the app greatly by choosing from one of eight different board schemes and from one of four different button designs.

  * new board schemes: Wood HD, Metal HD, Mono HD, Unicorn, incl. much internal rework to support more board schemes.
  * button designs: user can now select one of four button styles (Outline, Gradient, Combined, Flat) in the settings.
  * about: app can now lead users who are interested in collaboration to the app's GitHub

  Bugfixes:
  * About: button "remind me later" appears only if not called directly
  * Game: clicking on opponent name crashed if opponent had a name that contained a space


* v1.4.3
