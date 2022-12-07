There are two storyboards, one for iPhone and one for iPad.

The app starts with "**NoInternet**" as RootViewController.

In "**NoInternet**" it is checked at startup whether there is a connection to the Internet at all. If not, the app is terminated immediately with an error message. 

"**NoInternet**" checks a counter "AboutCount" at startup. If it is exactly 5, "**About**" is called to advertise the project.

All other calls are controlled by buttons for the iPhone via **iPhoneMenue** and for the iPad via **HeaderInclude**.

<img src="https://user-images.githubusercontent.com/2091581/205561909-54ac7ea0-a52f-4902-87ec-7d17b7269611.png" alt="iPhone" width="440" height="470"> 


<img src="https://user-images.githubusercontent.com/2091581/205561917-7f5d9600-2967-4bca-80b4-3f5004818d27.png" alt="iPhone" width="440" height="470"> 


The differences between iPhone and iPad are regulated by the two different storyboards.
I had originally developed the app for the ipad only. Since there is a lot of space on the iPad, I could also be generous with the menu.

But the menu was a poor solution for the iPhone. It was all tiny. So I decided for the iPhone to solve the menu navigation via a NavigationBar.
### iPad
![Bildschirmfoto 2022-12-07 um 09 22 02](https://user-images.githubusercontent.com/2091581/206126372-e9183045-e21a-480f-af25-b12cd834ba3e.png) 

You can find this button bar on the iPad on almost every view of the app. This is the central menu navigation. So that it is always the same, it was described in HeaderInclude.h and included in (almost) every ViewController via "#include HeaderInclude.h ". And called by
 
    if([UIDevice currentDevice].userInterfaceIdiom == UIUserInterfaceIdiomPad)
        [self.view addSubview:[self makeHeader]];


### iPhone
![Bildschirmfoto 2022-12-07 um 09 30 58](https://user-images.githubusercontent.com/2091581/206128157-af34e81f-c1c2-4ac1-8363-0d8e98aba5de.png)

Since there is much less space available on the iPhone, you can call the central menu guide Via this button 
![menue](https://user-images.githubusercontent.com/2091581/206129029-a3cb2cb0-cd9a-49f4-8f0d-315c15f713c5.png). 


![Simulator Screen Shot - iPhone 14 - 2022-12-07 at 17 56 13](https://user-images.githubusercontent.com/2091581/206242303-e09d0041-8fa0-4873-b8a6-40de33dbf25f.png)
