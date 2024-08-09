#  <p align="center"> **How to enable Source Control on Power BI** </p>
 <p align="center"> #VsCode   #Git   #Power_BI   #Windows </p>

***


1 - Install Vscode on your windows. It can be downloaded from https://code.visualstudio.com/

2 -  Install Git. It can be downloaded from https://git-scm.com/download/win .

3 - After the Git installation go to Git CMD and than:
3.1 - Set your user name:
 
 ```
  git config --global  user.name <your_git_user> 
 ```
3.2 - Set your e-mail address:
 
 ```
  git config --global  user.email <your_git_email> 
 ```
4 - On Power BI, go to Options and Settings > Options > Preview Features and enable 'Power BI Project (.pbip) save option'.

5- Open/create your power BI file and save as 'Power BI projects Files (*.pbip)'.
   It is a good practice to create a new folder content for this new power BI project.
   After that, notice that will be created two aditional  folders Dataset and Report.

6- Open your power bi project file folder on VsCode.
      Notice the sub-folders structure on VSCode:
   
![image](https://github.com/user-attachments/assets/83d691e5-8d79-4c0a-813e-e0beead9c0a2)

7- On VsCode go to Source Control and choose 'Initialize Repository', include a comment and click on 'Commit'.

8- Create a new repository on your github and copy the url.
 
9- On Source Control menu, go to Remote and hit 'Add Remote', now you can add your Github Repository url.
 
![image-1](https://github.com/user-attachments/assets/7b837898-ced4-4c60-9d20-2fdd8b29e878)

 
10- After that hit "Publish Branch".

11- Switch to Github and than you can the code in the main branch.

 ![image-2](https://github.com/user-attachments/assets/c104d2e1-6f91-4e49-88ff-2cfdbf096a8a) 

12- Now you can, for example, create a Readme file on your github repositoy and backing to VsCode hit in "Sync",this action will pull and push commits from and to your main branh.

 ![image-3](https://github.com/user-attachments/assets/567752f0-e2e1-41fb-b826-97c08cd4666c)
 
13- After that you can notice your Readme file in your local folder

![image-4](https://github.com/user-attachments/assets/3b7bd056-11bd-482d-b7ae-d1b277227c17)

 *Now you can change your power BI project and use git normally.* 😉


