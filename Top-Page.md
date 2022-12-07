The challenge was to read and parse the HTML code from this website and then use that as the basis for the app. With the TopPage this was relatively easy. 

This is how it looks on the iPad or iPhone

<img src="https://user-images.githubusercontent.com/2091581/201664013-bf85397b-1fa6-47c7-9cb0-45b463a2a86e.PNG" alt="iPhone XR" width="300" height="130"> 

<img src="https://user-images.githubusercontent.com/2091581/201664022-2558d7c6-5331-4fa0-8007-839d5d68300e.PNG" alt="iPad 7" width="300" height="220"> 

it is a standard ViewController with some Buttons and a TableView.

Unfortunately, it is never guaranteed that the cookie is set. That's why we always call login (with the data from NSUserDefaults) in viewWillAppear before we call "http://dailygammon.com/bg/top".

## Buttons

As you can see on the two screenshots above, there are small differences between iPad and iPhone in the upper area (Mainly, the differences between iphone and iPad are regulated by the two different storyboards. ):
### iPad
![Bildschirmfoto 2022-12-07 um 09 22 02](https://user-images.githubusercontent.com/2091581/206126372-e9183045-e21a-480f-af25-b12cd834ba3e.png) 

You can find this button bar on the iPad on almost every view of the app. This is the central menu navigation. So that it is always the same, it was described in HeaderInclude.h and included in (almost) every ViewController via "#include HeaderInclude.h ". And called by
 
    if([UIDevice currentDevice].userInterfaceIdiom == UIUserInterfaceIdiomPad)
        [self.view addSubview:[self makeHeader]];


### iPhone
![Bildschirmfoto 2022-12-07 um 09 30 58](https://user-images.githubusercontent.com/2091581/206128157-af34e81f-c1c2-4ac1-8363-0d8e98aba5de.png)

Since there is much less space available on the iPhone, you can call the central menu guide Via this button 
![menue](https://user-images.githubusercontent.com/2091581/206129029-a3cb2cb0-cd9a-49f4-8f0d-315c15f713c5.png). 
