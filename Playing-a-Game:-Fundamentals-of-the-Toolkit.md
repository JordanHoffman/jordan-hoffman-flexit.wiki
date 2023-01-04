# Playing a Game From Start to Finish

In this walkthrough, we will play a beginner level game in order to learn how to use the toolkit.

## Choosing Our Game
We will not worry about logging in right now. From the [FlexIt Home Screen](https://play-flexit.herokuapp.com/), let's just click on the second puzzle within the "easy" category. The "easy" category is selected by default (all selections get highlighted orange). If you select another difficulty level, you will see it become highlighted orange.

_After clicking the puzzle button titled "2", you should be presented with a new screen that looks like this:_

<img src="https://user-images.githubusercontent.com/3758913/210015065-b7f38d48-7441-4542-b0bd-a3442ab50034.png" width="600px" />
<br /><br />

## Creating Flexblocks
To our right we can see the goal puzzle that we are trying to recreate. In the center in our blank workspace represented by an empty white canvas. To our left is the toolKit. Lets add our very first CSS Flex-styled container, or as it's called in this game **"flexblock"**, to the canvas. Right below the toolKit is the section called "FlexBlock Creation". There's only one option available which says "inside". Click it and see what happens.

Your canvas should now have a red flexblock in it at the top-left corner. Click "inside" two more times to create three flexblocks total.

_As we click "inside", we create more flexblocks within our workspace._

<img src="https://user-images.githubusercontent.com/3758913/210086733-8c6588db-1b35-4988-b575-3f80bb2bae75.png" width="600px" />
<br /><br />

## Selecting Different Flexblocks
Notice how there is a purple animated outline around the entire canvas. This means that our canvas is currently selected. Try clicking on the last flexblock we created. Now see how the outline switches to cover that specific flexblock. The outline will always let you know what is currently selected.

## Deleting Flexblocks
Make sure the last of the three flexblocks is selected. More options have appeared in our toolkit now since we have an actual flexblock selected rather than the canvas. Specifically there is a large "DELETE" button in the creation section of our toolkit. Click on it to delete this unecessary flexblock.

_Be aware that deleting a flexblock will delete all flexblocks within it, known as its children. You will be given a confirmation prompt if the flexblock you are trying to delete has children._

## Resizing Flexblocks
Let's start trying to solve this puzzle. We need our two remaining flexblocks to be taller. Select the first one. Now within the toolkit, find the "Height" option within the "FlexBlock Details" section. As its name suggests, this allows us to control the height to be greater/smaller with the arrow buttons. Click to increase it to the size of 4. Now select the second flexblock and do the same.

_You can play around with "Width" as well to see what it does. You will get popups letting you know when there isn't enough room to further increment the height or width. If you followed the above instructions, our puzzle should currently look like this:_

<img src="https://user-images.githubusercontent.com/3758913/210088077-33701556-7dff-4a73-a953-2ac7d82cd9d1.png" width="250px" />
<br /><br />

## Creating Flexblocks within Flexblocks: Understanding Layers
Select our first red flexblock again. Now within the creation section, click "inside". Notice that we now have a 1 x 1 green flexblock within our red one. If you look above at the "layer legend", you will see that it provides us with a handy guide to know who many layers deep each of our flexblocks are. The beginning layer is the white canvas. Direct children of the canvas will be red flexblocks. Direct children of red flexblocks will be green flexblocks, and so on according to the legend. Select the second flexblock and do the same thing, clicking "inside" again.

Each of our red flexblocks should contain a child green flexblock. As long as you have room, you can keep adding children to flexblocks. But the amount of room you have depends on whether your "Flex Direction" is "row" or "column". This is a more advanced topic that is covered in the lesson on [Flex Direction & Its Side Effects](https://github.com/JordanHoffman/jordan-hoffman-flexit/wiki/Flex-Direction-&-Its-Side-Effects). 

_After adding a child to each of our red flexblocks, our puzzle should look like this:_

<img src="https://user-images.githubusercontent.com/3758913/210089084-0644c0c2-c5f2-4e1e-8fd9-11c0e96e92ff.png" width="250px" />
<br /><br />

## Flex Styling: Justify Content
In this step, we will begin arranging the locations of our flexblocks. We can see from the "Goal" section that the two red flexblocks seem to be evenly spaced within the white canvas. Lets try to do that. Select the white canvas so that it's outlined. Now, within "FlexBlock Details", find the "Justify Content" dropdown. Click it and select the option that says "evenly". Our two red flexblocks along with their green child flexblocks should now be justified so that there is equal space among the gaps between and around them.

This is just how it works when coding. We can consider our white canvas to be an HTML container element like a `div`. Part of its CSS styling includes: `display: flex` to allow it to use flex properties. When we chose the option of "evenly", it was the equivalent of adding code in our CSS styling to be: `justify-content: space-evenly`. This literally justifies the spacing of its direct children. You can refer to this [justify-content mdn reference](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content) for all the coding options of `justify-content`.

_You are welcome to play around "Justify Content", but if you followed the above instructions our puzzle should look like this:_

<img src="https://user-images.githubusercontent.com/3758913/210090775-67a1b1eb-2924-4969-8d90-f67fb817bc6f.png" width="250px" />
<br /><br />

## Flex Styling: Align Items
Our puzzle is getting closer to completion. We saw how "Justify Content" controlled the spacing of the children within our canvas. Now lets see how "Align Items" works. Click on the first red flexblock to select it, and make sure not to click on the green flexblock within it. Similar to the CSS flex property `justify-content`, the flex property `align-items` also affects the direct children, but along the opposite axis. Whereas `justify-content` currently worked on the horizontal axis, `align-items` will work on the vertical (however this can reverse depending on whether "row" or "column" is selected for "Flex Direction". This advanced topic is covered in the lesson on [Flex Direction & Its Side Effects](https://github.com/JordanHoffman/jordan-hoffman-flexit/wiki/Flex-Direction-&-Its-Side-Effects)). 

Now, within the "FlexBlock Details" section, click on the dropdown for "Align Items" and select "end". See how the alignment of the child green flexblock changed from being at the top or "start" of its parent red flexblock to being at the bottom or "end". Within code, this is the equivalent of adding the styling: `align-items: flex-end` to our red container `div`. You can refer to this [align-items mdn reference](https://developer.mozilla.org/en-US/docs/Web/CSS/align-items) for all the coding options of `align-items`.

_Our puzzle should now look like this. Only one more step to go!_

<img src="https://user-images.githubusercontent.com/3758913/210092455-0585fdbc-be6e-43ca-9e9f-2bce5f433226.png" width="250px" />
<br /><br />

## Flex Styling: Align Self & Completing Our First Puzzle!
For the final step, we will learn how the flex styling property `align-self` works. Whereas `justify-content` and `align-items` affected the direct children of what we selected, `align-self` will affect exactly what we select. Lets see this in action. Click on the second red flexblock, making sure not to click on its green child flexblock. Now, click on the dropdown all the way at the bottom labeled "Align Self", and select "end".

Notice this time that instead of the child green flexblock being affected, the red flexblock itself had its vertical alignment shifted to be at the bottom of its parent white canvas. This special property works the same way in coding and allows more fine-grained control when you need it. Keep in mind that "Align Self" always starts off as "default", meaning that it will follow the alignment set by its parent container's "Align Items" value. This is how it would normally function in code if a value was never set. Changing it to another value is what allows it to break away from its parent's "Align-Items" styling.

And that's it! Our puzzle is done. All that is left is to click the submit button at the top-right of the "Workspace" area. After submitting our puzzle, if we perfectly matched the "Goal" puzzle we will be presented with a screen showing that we won, and then be taken back to the Puzzle Select Page. But if we were missing something or had something extra, red flashing borders will briefly appear around specific pieces of the puzzle to give us hints about what's wrong. 

_Enjoy your first win!_

<img src="https://user-images.githubusercontent.com/3758913/210095517-f4af2175-0b0c-4508-9321-f2a25c253df0.png" width="600px"/>
<br /><br />

## Next Steps
Feel free to tackle all the puzzles if you're accustomed to the way `display:flex` works. But if you're new to learning this, you should know that we did not cover the "Flex Direction" option within the toolkit during this lesson. It can become confusing if you're not familiar with it, and I highly recommend you go through the lesson: [Flex Direction & Its Side Effects](https://github.com/JordanHoffman/jordan-hoffman-flexit/wiki/Flex-Direction-&-Its-Side-Effects).


