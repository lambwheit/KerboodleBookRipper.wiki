
Information for using the Data.js response to find the urls to download all the pages:

The Data.js request seems to be done for all ebooks at the moment, it superseded the use of directly requesting the XML file.
Obtaining the XML

# Obtaining the XML

![](https://i.imgur.com/NVy99BA.png)

Above shows an example of a non-predictable ending for a page, however the Data.js request contains all of the pages in order. There are other types of non-predictable ending.

![](https://i.imgur.com/wuzckp8.png)

First, reload the page and search for the Data.js network request and open the response tab. Then copy the entire response, note in firefox-based browsers, you can filter by request type as was done in the images to js.

![](https://i.imgur.com/ADxoT9s.png)

Then switch to the console tab and paste the response into the entry area and press enter.

![](https://i.imgur.com/a53zPhX.png)

The type in `ajaxData` and use the autocomplete on the index for the index key beginning with `cat`.

![](https://i.imgur.com/Eva15Ja.png)

Then press enter, right-click the result and press copy object.
![](https://i.imgur.com/Hq5UE1z.png)
![](https://i.imgur.com/9bmo9MK.png)

Then paste this XML into notepad and then save the file.

# Converting the XML into a URL store
![](https://i.imgur.com/K7FmeLU.png)

Instead of running the normal program run the XML ripper.
![](https://i.imgur.com/pvvisea.png)

Enter the path of the XML file into the program.

![](https://i.imgur.com/TeexuzQ.png)

Enter the path to the URL store.

![](https://i.imgur.com/OS58bjs.png)

This shows the completion of the XML ripping operation.

# Use the URL store in the URLDownloader

![](https://i.imgur.com/96aeqld.png)

Enter the path to the URL store.

![](https://i.imgur.com/O8fqKdT.png)

Enter the path for the folder where the images are saved.

![](https://i.imgur.com/PvYmcUo.png)

Enter the path to save the PDF.

![](https://i.imgur.com/ICoXz8c.png)

This shows the completion of the PDF save operation.
