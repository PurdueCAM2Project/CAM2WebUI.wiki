This page will walk you through some guides on synchronizing google fusion table. If you have not finished the document [Upload and Create Fusion Table](https://github.com/PurdueCAM2Project/CAM2WebUI/wiki/Upload-and-Create-Google-Fusion-Table), finish that first and continue to this document.


## Add the script to the spreadsheet

* Now we're ready to add our script to our spreadsheet. Back at your spreadsheet, go to Tools --&gt; Script Editor and paste the [script code](https://gist.github.com/chrislkeller/3013360#file-spreadsheet_to_fusion_tables-js). On [Line 9](https://gist.github.com/chrislkeller/3013360#file-spreadsheet_to_fusion_tables-js-L9) I add my Fusion Table's Table ID...

        // Add the encrypted table ID of the fusion table here
        var TABLE_ID = '17xnxY......';

* **Optional**: if you have multiple header rows, put the row number of the first data row on this [line](https://gist.github.com/chrislkeller/3013360#file-spreadsheet_to_fusion_tables-js-L12):

            var FIRST_DATA_ROW = 2;

* **Optional**: if you want to allow the spreadsheet to have different columns than the table, change the [line 15](https://gist.github.com/chrislkeller/3013360#file-spreadsheet_to_fusion_tables-js-L15) value to "false":

            var REQUIRE_SAME_COLUMNS = true;

* Click save. You will be prompted to give the project a name. "Update Fusion Tables" works. Click the save icon or go to File --&gt; Save.

* Click Resources  --> Developer's Console Project. Enter the Project Number for the project you just created.

![](http://archives.chrislkeller.com/blog-images/2012/01/developer_console_project.png)

* Reload the spreadsheet and you will see a new menu item next to help. Mine reads "Sync Spreadsheet To Fusion Table." Click the menu item and you will see an option to "Update Fusion Table."

![](http://archives.chrislkeller.com/blog-images/2012/01/37380960-2012-01-31_11h30_49.png)

* Now just add some new information to your spreadsheet and click "Update Fusion Table." The application will ask you to authenticate. Once you click OK, your spreadsheet data should be synced with your Fusion Table.

![](http://archives.chrislkeller.com/blog-images/2012/01/37380965-2012-01-31_11h40_29.png)