Before we start, you need these to run linux smoothly
***Recommended:***
1) 4-8 GB of RAM or higher
2) Core i3 10th gen or higher (Core i5 or higher for safeboot)
3) 100 GB of free space on the hard disk or more

**Minimum Requirements:**
1) 20GB of Free Space
2) 2GB of RAM 
3) Core i3 or higher.
By default all Macs come with the minimum requirements. Certain cases like change in hardware during repair may occur, so be sure to check all the specs before proceeding to install.

External drives are supported. Use an SSD with Type C connector for a hassle free experience.
Note that the internal SSD becomes slow on macOS after installing Linux. If that's something that you can bare, you can proceed to install on the internal drive, otherwise get a external drive.
 
If you're using the internal SSD, create a partition of the desired size in disk utility:

<img width="1093" height="531" alt="image" src="https://github.com/user-attachments/assets/ce3c6751-488a-4108-bfc0-536612e5c909" />
There is a partition button on the top left. Click on it and there should be a menu:

<img width="902" height="479" alt="image" src="https://github.com/user-attachments/assets/d193c572-c187-4847-a50d-8e666cdbbc05" />

A popup should appear, click on Add partition.

<img width="902" height="479" alt="image" src="https://github.com/user-attachments/assets/4b1d30ca-b106-4314-9f53-5ff3c1637a6a" />

Now set the desired name of the partition and size. Then click on Disk format menu. By default it is APFS, we should change it to exFAT. 

<img width="902" height="479" alt="image" src="https://github.com/user-attachments/assets/f73149d1-4c46-4470-bf3d-7b06caeec148" />

The final options should look similarly this:

<img width="902" height="479" alt="image" src="https://github.com/user-attachments/assets/067663b4-96b7-41ed-8346-0fd21ea4e16a" />

Then click on "Apply" \
***This process is not needed if using an external SSD.***
# Installation Process
This part will be more interactive and less boring. So lets get started.

<img width="1023" height="583" alt="image" src="https://github.com/user-attachments/assets/5dad1674-10e8-44a0-8ad6-424cbf6ad95a" />

You will be greeted with this page. Select your preferred language in the menu.

<img width="1023" height="583" alt="image" src="https://github.com/user-attachments/assets/63f3e42a-ed4b-4df6-9492-b3883cb88b6e" />
Select your location. Don't be scared, this is there to set your time zone. Linux does not steal or store you location data like Windows does. 
<img width="1023" height="583" alt="image" src="https://github.com/user-attachments/assets/fc26ba06-874e-4d77-aeac-dc8f112458d3" />
Select your default keyboard layout. If you're using a Macintosh Keyboard (Like the Magic Keyboard) you may want to select the one as highlighted above. To test the keys, use the given "Type here to test" text box to type every key to make sure its your desired keyboard layout. You may add a shortcut to switch keyboard layouts, if desired.

Now select manual partitioning. 
<img width="1023" height="585" alt="image" src="https://github.com/user-attachments/assets/3480fb7a-829a-4a25-a957-d1e8baa54be3" />
Click on next. Go to the "Partitioning" Section to continue installation.
