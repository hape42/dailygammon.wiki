From version 1.4 it has become a bit easier to create new designs for boards.

Only a few steps are necessary. 
For a new board the following graphics and colors must be provided. The developers can then add this in a few minutes and all users of the app can use the new boards.
![wood](https://user-images.githubusercontent.com/2091581/209406156-53dd5dbe-a222-487c-8e57-ed2cba6d31bd.png)
![arrow_up](https://user-images.githubusercontent.com/2091581/209406270-0e6979b6-b567-4829-8af8-2b1d6720c745.png)

Here's the steps you need to perform to create a new board design:

## Step 1: pick the next number and create an issue that you're working on it

* In xcode, go to the asset catalog and you should see folders named 1,2,3, ... 
* Create a new folder with the next unused number, e.g. 8. Please don't skip numbers.
* Copy all assets in folder 5 to your folder, e.g. arrow_down, background, etc. For each of these assets you should provide new images or colors.
* Create an issue here in github so that nobody else tries to pick the same number.

## Step 2: Register your new design in the code of the app

To register your design you need to write (or rather copy/paste) a tiny bit of code. Don't worry, it's easy.

* Open BoardSchemeVC.m
* At the beginning of this file you'll see the declaration of a variable boardsArray. Head to the end of this declaration, which should look like this:

<pre><code>@{ @"number"      : [NSNumber numberWithInt:7],
    @"name"       : @"Mono HD",
    @"colorLight" : @"Light",
    @"colorDark"  : @"Dark"},
nil];</code></pre>

Let's assume you want to add design #8, which you want to call "Incrediboard" and where the color of checkers are pink and blue.

Copy and paste the four lines above and adjust them, so that it looks like this:
<pre><code>
<@{ @"number"     : [NSNumber numberWithInt:7],
    @"name"       : @"Mono HD",
    @"colorLight" : @"Light",
    @"colorDark"  : @"Dark"},
@{ @"number".     : [NSNumber numberWithInt:8],
    @"name"       : @"Incrediboard",
    @"colorLight" : @"Pink",
    @"colorDark"  : @"Blue"},
nil];></code></pre>

Now you should be able to build a new version of the DG app in xcode and run it in the simulator; go to settings, scroll down (in the simulator, click+drag) and select your design.

Not quite unexpectedly, your design will look exactly like the design you've copied. But as soon as you start changing assets in the asset catalog you will see them reflected in the simulator.

These are the files you change to change your design:

asset name | dimensions x, y | Explanation
-----------+-----------------+------------
board      | 702 x 548       | a copy of your board to be shown in the settings. First do the whole design, then take a screenshot.

    

