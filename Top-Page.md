The challenge was to read and parse the HTML code from this website and then use that as the basis for the app. With the TopPage this was relatively easy. 

This is how it looks on the iPad or iPhone

<img src="https://user-images.githubusercontent.com/2091581/201664013-bf85397b-1fa6-47c7-9cb0-45b463a2a86e.PNG" alt="iPhone XR" width="300" height="130"> 

<img src="https://user-images.githubusercontent.com/2091581/201664022-2558d7c6-5331-4fa0-8007-839d5d68300e.PNG" alt="iPad 7" width="300" height="220"> 

it is a standard ViewController with some Buttons and a TableView.

Unfortunately, it is never guaranteed that the cookie is set. That's why we always call login (with the data from NSUserDefaults) in viewWillAppear before we call "http://dailygammon.com/bg/top".

As you can see on the two screenshots above, there are small differences between iPad and iPhone in the upper area. 
The menu navigation is explained [here](https://github.com/hape42/dailygammon/wiki/View-Hierarchy).

## Buttons

