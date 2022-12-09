The challenge was to read and parse the HTML code from this website and then use that as the basis for the app. With the TopPage this was relatively easy. 

This is how it looks on the iPad or iPhone

<img src="https://user-images.githubusercontent.com/2091581/201664013-bf85397b-1fa6-47c7-9cb0-45b463a2a86e.PNG" alt="iPhone XR" width="300" height="130"> 

<img src="https://user-images.githubusercontent.com/2091581/201664022-2558d7c6-5331-4fa0-8007-839d5d68300e.PNG" alt="iPad 7" width="300" height="220"> 

it is a standard ViewController with some Buttons and a TableView.

Unfortunately, it is never guaranteed that the cookie is set. That's why we always call login (with the data from NSUserDefaults) in viewWillAppear before we call "http://dailygammon.com/bg/top".

As you can see on the two screenshots above, there are small differences between iPad and iPhone in the upper area. 
The menu navigation is explained [here](https://github.com/hape42/dailygammon/wiki/View-Hierarchy).

## Buttons

The refresh button should be self-explanatory. 
Time passes on the server. But a constant query I did not want to install because of the prerformance.

![Bildschirmfoto 2022-12-09 um 09 56 25](https://user-images.githubusercontent.com/2091581/206664408-2d3e409e-15f2-40f9-b562-e309fc47c5ef.png)

If the user taps one of these 4 buttons, the list is reordered accordingly and a post request is sent to http://dailygammon.com/bg/profile/pref.
![Bildschirmfoto 2022-12-09 um 09 56 53](https://user-images.githubusercontent.com/2091581/206664456-6fb27b8f-962e-4fa7-8814-45a96212c545.png)

The sorting will be saved in the settings of dailygammon.

![Bildschirmfoto 2022-12-09 um 17 06 54](https://user-images.githubusercontent.com/2091581/206743680-dfb1575a-e610-4792-afff-a023a82af159.png)
If the user taps one of these 4 buttons, the list is reordered accordingly and a post request is sent to http://dailygammon.com/bg/profile/pref.

The sorting will be saved in the settings of dailygammon.

In addition, you can sort by the column titles, both ascending and descending. 
The active sorting is stored in NSUserDefaults.

## Parse HTML

The most interesting part takes place in **-(void)readTopPage**. There the [HTML](https://github.com/hape42/dailygammon/wiki/Top-Page-HTML) page is parsed and the important information is put into an array
