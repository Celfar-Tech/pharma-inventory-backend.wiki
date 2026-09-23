### Step 1: Open the saved workstation with name `Sameena_dev` using the shortcut on the desktop

- This is a password-less login to the VPS dev environment using the user `sameena_dev` 
- The workspace right side window will point to the dev directory `/home/sameena_dev/pharma/pharma-inventory-backend` which serves as backend code for the dev URL: `https://dev.api.pharma-connect.in`
- Once opened we will see below window
<img width="1176" height="729" alt="image" src="https://github.com/user-attachments/assets/0dd3fa15-1d78-47aa-adce-98eb583ac79b" />

- Click on the icon in red box highlighted in the above image to start the sync, we will see the below pop-up window
<img width="1118" height="719" alt="image" src="https://github.com/user-attachments/assets/d266eae6-e4bb-48e5-ba76-60c413b14bbf" />

- Select the correct File Mask settings and click OK and Start the sync, followed by this we will see another widow to start the sync, click on yes, to start the sync
<img width="840" height="592" alt="image" src="https://github.com/user-attachments/assets/48b379be-2b11-4887-84b4-80c005b15258" />

- Next open backend folder in the vs code and open terminal, ssh into sameena_dev user using `ssh sameena_dev@`

- cd into your project folder : `cd pharma/pharma-invetory-backend`

- start the backend server by running `npm run dev`.

You are good to go for the backend development. Cheers ...