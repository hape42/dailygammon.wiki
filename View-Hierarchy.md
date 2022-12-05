
![Bildschirmfoto 2022-12-05 um 06 57 52](https://user-images.githubusercontent.com/2091581/205561909-54ac7ea0-a52f-4902-87ec-7d17b7269611.png)
![Bildschirmfoto 2022-12-05 um 06 57 15](https://user-images.githubusercontent.com/2091581/205561917-7f5d9600-2967-4bca-80b4-3f5004818d27.png)

The app starts with "**NoInternet**" as RootViewController.

In "**NoInternet**" it is checked at startup whether there is a connection to the Internet at all. If not, the app is terminated immediately with an error message. 

"**NoInternet**" checks a counter "AboutCount" at startup. If it is exactly 5, "**About**" is called to advertise the project.

All other calls are controlled by buttons for the iPhone via **iPhoneMenue** and for the iPad via **HeaderInclude**.

