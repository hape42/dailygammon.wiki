_This is a living document containing daily gammon app team's current priorities as well as release notes for previous releases. Future roadmap last updated 30. December 2022._

# Future

The following is a summary of the team's backlog for the next few months. Some completed items are included to provide the context and progress of the work.

(Scroll to [Release Notes](https://github.com/hape42/dailygammon/wiki/Roadmap#release-notes))

## Code revision
The code was originally developed by one person. It was never originally intended that others would need to understand the code. Much of it has grown over time and has become far too large and confusing. The code needs to be reworked class by class and method by method. 

## More Boards
The currently released version is fixed to 4 possible boards. The board selection must be restructured so that any number of boards can be displayed and selected. New boards must be easy to integrate into the app.

## Chat Problems 
There are always problems that are somehow related to the chat . It is very difficult to find the right place to fix the chat issues effectively. Before that, the code must be restructured and divided into smaller classes. This is a job that only an expert or someone with a lot of experience can do. 

## replace deprecated methods
very many warnings (>100) have to be processed

## Rating Chart
the current graphics library is outdated. A more modern library with zoom options and a more elegant display would be great.

## Improve Chat
It would be great if I could select text blocks or phrases in the chat window. This would speed up the game enormously and save typing the same standard phrases over and over again.

## Chat history
Could you implement a chat history? Something like WhatsApp? Where then automatically always my conversations from games and messages with a player are stored.

## iOS notifications
>Would be great to have iOS notifications when it's my turn to move/invited to a new game in the future if possible.

To do this, the app must continuously connect to the dailygammon server at all times and check if there is a match to play. This costs data volume and battery. In addition, apple does not display the badge (the red number on the app icon) 100% correctly. It is an interesting issue for the developer. Maybe that's why I'll tackle it in the near future.
# Release Notes

* v1.4.4

* v1.4.3
