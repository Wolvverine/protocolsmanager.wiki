## Template
Template has general pattern with 8 elements:

<img src="https://raw.githubusercontent.com/mateusznitka/protocolsmanager/master/docs/img/docmap.png" width=70%>

As you can see, there are few sections:
1. Logo (optional) - **for now is 10:1 fixed aspect ratio**
2. Number of protocol - **name of file in DB**
3. City and date - **configurable**
4. Name - **configurable and mandatory**
5. Upper content - **configurable and optional**
6. Table of items
7. Content - **configurable and optional**
8. Signature
9. Footer - **configurable**

## Template create or edit
If you want to create or edit templates, go to Setup -> Plugins -> Protocols Manager.
To create new template, just fill empty fields and select options you want and click save. To edit template, choose one from list above and click edit.

![config](https://raw.githubusercontent.com/mateusznitka/protocolsmanager/master/docs/img/config.gif)

## Creating protocol
Go to Administration -> Users and click on user. Then go to Protocols Manager tab. As you can see, there is a list with user inventory (you must assign it in GLPI). To create protocol, select items, template and click on 'Create'. You can make a note for export if you want. 
You can make comments to every item. There isn't 'Comments' column in protocol if you don't fill at least one comment to item.

![export](https://raw.githubusercontent.com/mateusznitka/protocolsmanager/master/docs/img/generate_standard.gif)
