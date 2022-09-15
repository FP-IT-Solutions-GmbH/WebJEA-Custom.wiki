**Example**


***

![image](https://user-images.githubusercontent.com/100138349/190437186-2bfa7418-b2a8-4385-a6c5-44ff2b24b7f5.png)

In this case, the Button FPITBT001 is executing a script called FPITBT001.ps1 in the WebJEA Script Folder. The Script name needs to be the same as the Variable you create in the validation.ps1

The declaration in the validation.ps1 looks like this:

![image](https://user-images.githubusercontent.com/100138349/190440293-29cdc346-8ad9-46cb-b71c-2857025ec45a.png)


The Script FPITBT001.ps1 looks like this:
It gets a Parameter from WebJEA and returns it back.

![image](https://user-images.githubusercontent.com/100138349/190438190-4c447e38-e5a5-4d8c-be54-87c54c58dcc2.png)


Additionally we linked the first Dropdownlist (AD-Gruppe) with the Button with the .FORMGROUP Feature. (Only one Formgroup is possible, so only one Parameter can be passed to the script right now)


***


When we click on the newly created Button we get this view:

![image](https://user-images.githubusercontent.com/100138349/190440640-49eab255-8af8-4c1f-bdb4-56e89277aaf4.png)

The script is executed and the Output is displayed in the temporary Textbox. (The Textbox disappears after the next refresh)



***

This Feature is a nice addition if you already have a little scripts-collection that you want to display/execute on one Page without making a seperate Page for everything.
It could also be used if you have a long workflow and want to make steps in between.