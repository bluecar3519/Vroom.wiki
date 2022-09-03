# Options 

## Upload

When using the Vroom Application, below is an example of the file that the users can upload. The file structure uses pipe delimit to separate the following sections. The Right Answers and Total Tries Fields, the users can set the initial value to any positive integer. The typical values for these fields are zero.

* Identification Number (Id)
* Word
* Part of Speech
* Description
* Word Usage 
* Right Answers - Number of times the user spells the word correctly
* Total Tries - Total number time the user spells the word  

```
|abase|v.|lower; degrade; humiliate.|Anna expected to have to curtsy to the King of Siam; when told to cast herself down on the ground before him, however, she refused to abase herself, abasement, N.|0|0|
|abash|v.|embarrass.|He was not at all abashed by her open admiration.|0|0|
|abate||v. subside or moderate.|Rather than leaving immediately, they waited for the storm to abate.|0|0|
|abbreviate|v.|shorten.|Because we were running out of time, the lecturer had to abbreviate her speech.|0|0|
|abdicate|v.|renounce; give up.|When Edward VIII abdicated British throne, he surprised the entire world.|0|0|
```

<img src="https://github.com/bluecar3519/GettingStarted/blob/main/RepositoriesImages/Vroom/Options/Folder_Section.png" alt="Folder Section" height="600" width="1000">  

The user can change the Main Directory, which will append to the front of the Upload and Download Folders. After the user clicks the Upload Database Button, you will see the following message about the number record update to the database. The Download Filter Field is the percent of Right Answers divided by Total Tries.          

<img src="https://github.com/bluecar3519/GettingStarted/blob/main/RepositoriesImages/Vroom/Options/Success_Message.png" alt="Message Section" height="240" width="700">

You can remove all values in the database with the Delete Database Button. 

<img src="https://github.com/bluecar3519/GettingStarted/blob/main/RepositoriesImages/Vroom/Options/Danger_Zone_Section.png" alt="Danger Zone Section" height="200" width="800">