Welcome to the AutoOpenBOD wiki!

This plugin simply opens up any box of destructions that is in players inventory.

The plugin only does one job. opening boxes. so inorder to get this automated you need to rely on some bot settings.

1 - Setup the pick filter to take it from either from player's storage or in guild storage. I personally prefer guild storage mainly because all other chars can store the item into the guild storage and i can let the char thats opening the boxes to get them all from storage.

So for example, 

<img width="762" height="111" alt="image" src="https://github.com/user-attachments/assets/fd66cd09-3362-4086-8ea0-116645a706bb" />
<img width="533" height="101" alt="image" src="https://github.com/user-attachments/assets/747a0f2c-4bcb-45ce-b029-86009c24dd08" />

the above setting will let the char to take 10 boxes from the guild storage if there are any.

2 - as for the last step, you need to add the plugin function "OpenBOD" to a script. feel free to use the script below or modify it to your needs. note that the script stops the bot once the plugin function called this is intentional.

[DwOpenBoDScript.txt](https://github.com/user-attachments/files/22350730/DwOpenBoDScript.txt)


3 - Finally we need a condition to restart the bot again after x amount of time. Im using the following settings but feel free to do whatever you feel fits for you.
<img width="430" height="93" alt="image" src="https://github.com/user-attachments/assets/7f77bb6e-b062-4244-8d47-0c59e6d49025" />


Final note, make sure to set the bot to sell useless standard hp and mp pots. also make sure you set the storing of attributes stones for 16 and 17 deg as well as enhancers. you will runout of inventory space other wise.
