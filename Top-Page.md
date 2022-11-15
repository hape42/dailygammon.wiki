The challenge was to read and parse the HTML code from this website and then use that as the basis for my app. With the TopPage this was relatively easy. 

![Bildschirmfoto 2022-11-14 um 13 39 34](https://user-images.githubusercontent.com/2091581/201663163-77521927-b01a-43ab-afe4-e02a0eee39d3.png)
This is how it looks on a normal screen


![Bildschirmfoto 2022-11-14 um 12 43 51](https://user-images.githubusercontent.com/2091581/201651910-69ede1ea-44ff-4a63-919d-b75842c2c932.png)
I have zoomed this a little for readability


```
<HTML><HEAD>
    <TITLE>DailyGammon</TITLE>
</HEAD>
<BODY BGCOLOR=#CCCCCC>
<h1><img src=/images/dglogo_grey.gif width=255 height=83>
</h1>
<h2>Welcome to DailyGammon, hape42.</h2>
<TABLE border=0 cellpadding=0 cellspacing=0 BGCOLOR=#006600><TR><TD VALIGN=top>&nbsp;<IMG SRC=/images/die.gif ALT=DG WIDTH=16 HEIGHT=16 BORDER=0 ALIGN=middle>&nbsp;
<TD align=center>&nbsp;<A HREF=/bg/top><B><FONT COLOR=#FFFFFF SIZE=-1>Top Page</FONT></B></A>
<TD width=20 align=center><FONT COLOR=#99FF99>|</FONT><TD align=center><A HREF=/bg/lounge><B><FONT COLOR=#FFFFFF SIZE=-1>Game Lounge</FONT></B></A>
<TD width=20 align=center><FONT COLOR=#99FF99>|</FONT><TD align=center><A HREF=/bg/forum2><B><FONT COLOR=#FFFFFF SIZE=-1>Discussion</FONT></B></A>
<TD width=20 align=center><FONT COLOR=#99FF99>|</FONT><TD align=center><A HREF=/links.html><B><FONT COLOR=#FFFFFF SIZE=-1>Links</FONT></B></A>
<TD width=20 align=center><FONT COLOR=#99FF99>|</FONT><TD align=center><A HREF=/bg/logout><B><FONT COLOR=#FFFFFF SIZE=-1>Log Out</FONT></B></A>
<TD width=20 align=center><FONT COLOR=#99FF99>|</FONT><TD align=center><A HREF=/help><B><FONT COLOR=#FFFFFF SIZE=-1>Help</FONT></B></A>&nbsp;&nbsp;
</TD></TR></TABLE>
<p>
<TABLE CELLSPACING=3><CAPTION><FONT SIZE=+1>Matches where you can move:</font></caption>
<TR>
<TH align=left>#</TH><TH align=left>Event</TH>
<TH>Grace</TH>
<TH>Time Pool</TH>
<TH>Round</TH>
<TH align=right>Length</TH>
<TH>Opponent</TH>
</TR>
<TR>
<TD>1. </TD>
<TD><A HREF=/bg/event/96912>Weekday Warriors Champs #22</A></TD>
<TD align=center>30:50</TD>
<TD align=center>250:00</TD><TD ALIGN=center>2/7</TD>
<TD align=center>5</TD>
<TD ALIGN=CENTER><A href=/bg/user/32327>Santiago</A></TD>
<TD><A href=/bg/game/4736352/1/list>Review</A></TD>
<TD><A href=/bg/move/4736352/257>Play</A></TD>
</TR>
<TR>
<TD>2. </TD>
<TD><A HREF=/bg/event/94488>May 22 Championship</A></TD>
<TD align=center>5:40</TD>
<TD align=center>450:00</TD><TD ALIGN=center>3/9</TD>
<TD align=center>11</TD>
<TD ALIGN=CENTER><A href=/bg/user/31454>JonWilkinson</A></TD>
<TD><A href=/bg/game/4728451/0/list>Review</A></TD>
<TD><A href=/bg/move/4728451/2059>Play</A></TD>
</TR>
<TR>
<TD>3. </TD>
<TD><A HREF=/bg/event/96076>Slower Sevens Champs #22</A></TD>
<TD align=center>0:00</TD>
<TD align=center>649:38</TD><TD ALIGN=center>2/7</TD>
<TD align=center>7</TD>
<TD ALIGN=CENTER><A href=/bg/user/31013>E pluribus unum</A></TD>
<TD><A href=/bg/game/4737092/1/list>Review</A></TD>
<TD><A href=/bg/move/4737092/131>Play</A></TD>
</TR>
<TR>
<TD>4. </TD>
<TD><A HREF=/bg/event/92328>Twenty Years</A></TD>
<TD align=center>31:24</TD>
<TD align=center>750:00</TD><TD ALIGN=center>2/8</TD>
<TD align=center>20</TD>
<TD ALIGN=CENTER><A href=/bg/user/24394>DiceFish</A></TD>
<TD><A href=/bg/game/4709158/0/list>Review</A></TD>
<TD><A href=/bg/move/4709158/1362>Play</A></TD>
</TR>
</TABLE><p>
<p>View <A HREF=/bg/user/13014?days_to_view=30&active=1&finished=1>active matches</A>
or <A HREF=/bg/userevent/13014>active tournaments</A>. 
<p>Play <A HREF=/bg/lounge>new matches!</A>
<p>Modify my <A HREF=/bg/profile>profile and user settings!</A>
<p>Go and <A HREF=/bg/resign>resign</A> running matches!
<p>
<TABLE border=0 cellpadding=0 cellspacing=0 BGCOLOR=#006600><TR><TD VALIGN=top>&nbsp;<IMG SRC=/images/die.gif ALT=DG WIDTH=16 HEIGHT=16 BORDER=0 ALIGN=middle>&nbsp;
<TD align=center>&nbsp;<A HREF=/bg/top><B><FONT COLOR=#FFFFFF SIZE=-1>Top Page</FONT></B></A>
<TD width=20 align=center><FONT COLOR=#99FF99>|</FONT><TD align=center><A HREF=/bg/lounge><B><FONT COLOR=#FFFFFF SIZE=-1>Game Lounge</FONT></B></A>
<TD width=20 align=center><FONT COLOR=#99FF99>|</FONT><TD align=center><A HREF=/bg/forum2><B><FONT COLOR=#FFFFFF SIZE=-1>Discussion</FONT></B></A>
<TD width=20 align=center><FONT COLOR=#99FF99>|</FONT><TD align=center><A HREF=/links.html><B><FONT COLOR=#FFFFFF SIZE=-1>Links</FONT></B></A>
<TD width=20 align=center><FONT COLOR=#99FF99>|</FONT><TD align=center><A HREF=/bg/logout><B><FONT COLOR=#FFFFFF SIZE=-1>Log Out</FONT></B></A>
<TD width=20 align=center><FONT COLOR=#99FF99>|</FONT><TD align=center><A HREF=/help><B><FONT COLOR=#FFFFFF SIZE=-1>Help</FONT></B></A>&nbsp;&nbsp;
</TD></TR></TABLE>
</BODY></HTML>

```

This is how it looks on the iPad or iPhone

![IMG_2023](https://user-images.githubusercontent.com/2091581/201664013-bf85397b-1fa6-47c7-9cb0-45b463a2a86e.PNG)
iPhone XR
![IMG_0579](https://user-images.githubusercontent.com/2091581/201664022-2558d7c6-5331-4fa0-8007-839d5d68300e.PNG)
iPad 7