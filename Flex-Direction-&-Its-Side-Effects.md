# Flex Direction

In CSS flexbox styling, `flex-direction` can control whether your children are laid out horizontally or vertically within their parent container. Lets see this in action. From the FlexIt [Home Screen](https://play-flexit.herokuapp.com/select), pick any puzzle. We are not going to be completing it; we will just experiment with "Flex Direction" within the toolkit.

## Row vs. Column

Notice that in our blank canvas, the default selection within the toolkit for "Flex Direction" is "row". This is the same in code. If we were to create flexblocks, they would be horizontally added one after the other. If we click on "column", any flexblocks we create will be vertically added one after the other. Be aware that all child flexblocks will be deleted when you do this, otherwise it could risk breaking the puzzle if there wasn't enough room to change direction. Experiment with creating "row" and "column" flexblocks.

## Justification and Alignment Side Effects
If you completed the [Playing a Game: Fundamentals of the Toolkit](https://github.com/JordanHoffman/jordan-hoffman-flexit/wiki/Playing-a-Game:-Fundamentals-of-the-Toolkit) lesson, you'll remember how "Justify Content" affected the horizontal spacing and location between all our child flexblocks, and "Align Items" affected the vertical spacing and location. This is because the flexbox property `justify-content` always goes in the same axis as `flex-direction`, and `align-items` goes in the opposite axis. So when we choose "row" for "Flex Direction", then "Justify Content" will space horizontally like how a row functions, and "Align Items" will space vertically like how a column functions. But when we choose "column" for "Flex-Direction", then "Justify Content" will space vertically and "Align Items" will space horizontally. Just remember that "Justify Content" always follows the same direction as "Flex-Direction". It may seem tricky, but it works the same way in code and it's an important lesson to learn when styling.

Use this table as a reference if you get confused:

<table>
    <caption>How Flex Direction Row & Column Affect Justification & Alignment</caption>
    <thead>
        <tr>
            <th></th>
            <th>Justify & Align: Start <br />(default)</th>
            <th>Justify: End</th>
            <th>Justify: Evenly</th>
            <th>Align: End</th>
            <th>Align: Center</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="center" valign="middle"><strong>Direction: Row</strong></td>
            <td align="center" valign="middle"><img src="https://user-images.githubusercontent.com/3758913/210103657-34a1fd3c-c9a9-4182-b0d5-4ecb37e485b7.png" width="150px" /></td>
            <td align="center" valign="middle"><img src="https://user-images.githubusercontent.com/3758913/210104747-0da470d8-7253-4c05-ae58-6f8efd0c9dfd.png" width="150px"/></td>
            <td align="center" valign="middle"><img src="https://user-images.githubusercontent.com/3758913/210105252-412c1325-5666-49ea-a44a-153cfc114bdb.png" width="150px" /></td>
            <td align="center" valign="middle"><img src="https://user-images.githubusercontent.com/3758913/210105335-6dfdf71d-9085-40d3-883c-fd6cfcbf4886.png" width="150px"/></td>
            <td align="center" valign="middle"><img src="https://user-images.githubusercontent.com/3758913/210105384-d69a0af4-1168-4d6e-9239-7f06cfba204c.png" width="150px" /></td>
        </tr>
        <tr>
            <td align="center" valign="middle"><strong>Direction: Column</strong></td>
            <td align="center" valign="middle"><img src="https://user-images.githubusercontent.com/3758913/210105509-339ff807-1404-4f1c-828f-0696124ab9c6.png" width="150px" /></td>
            <td align="center" valign="middle"><img src="https://user-images.githubusercontent.com/3758913/210105562-a1abc4c1-5bdf-499b-b764-d2acc8122964.png" width="150px" /></td>
            <td align="center" valign="middle"><img src="https://user-images.githubusercontent.com/3758913/210105586-32b725f1-e280-4f09-9b45-fb5199e6c726.png" width="150px" /></td>
            <td align="center" valign="middle"><img src="https://user-images.githubusercontent.com/3758913/210105643-ec9b93cb-aec8-47fa-bddb-416da46e7449.png" width="150px" /></td>
            <td align="center" valign="middle"><img src="https://user-images.githubusercontent.com/3758913/210105681-0facae91-ed26-47ea-b117-db64fbde93bb.png" width="150px" /></td>
        </tr>
    </tbody>
</table>
  