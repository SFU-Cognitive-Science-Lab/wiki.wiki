As you go about using this wiki, you may come across a number of issues, or have some questions about how to create pages. This page will seek to provide possible solutions to frequently encountered problems.

### Markdown help:

https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet

### Problem: Broken Links (Red text Appears)
For the most part, a broken link will be the result of an oversight having been made during the transfer from our old domain to GitHub. In other cases, the broken link has been carried over from where it was broken previously.

Possible Solution: Check if the page being linked to actually exists and correct the link accordingly.

* Click on the edit button to see what the link syntax looks like
* Go into the pages tab on the upper right corner of the Github screen. Ensure that the page being linked to is in this folder. 
* Go to that page in a separate tab; ensure that the name of the page directly matches the text given in the link
eg. If the page name is "Category Structures with transfer", check to see that the link reads as follows: 

> `[[Category Structures with Transfer]]`

> `[[Category_Structures_with_Transfer]]`

> * and not any of the following:

> `[[Category Structures with Transfer | transfers have structure]]` 
> * NOTE: This structure can be used correctly, as it allows you to link directly to a specific block of text on another page, but if the link is currently broken, it may be easiest to simply remove the secondary text so that it at least takes you to the correct page.

If the link is a part of a list, ensure that there is a space between the * and the link

> `* [[example link]]`

* If the broken link is an image file, and the text matches the name of the file exactly (including the filetype extension), ensure that the file directory path is correct. As of Aug 2016, most image files are in the 'images' file. As of Sep 2016, most images are now correctly formatted, it may be required that you simply press 'edit page', and 'save page' to view the image files.

> `[[images/FBRTOneRel.png]]`