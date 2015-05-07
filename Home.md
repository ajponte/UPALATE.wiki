Welcome to the UPALATE wiki!
![](http://i.imgur.com/Anc3eGl.png)

#Getting Started

##Steps

### 1) Run npm install
You may need sudo

    sudo npm install

### 2) Start mongod
in a separate terminal window, run
 
    mongod --dbpath data/db

All db files will be in the directory data/db.  If the directory does not exist, you may need to create it.

### 3) Navigate to http://localhost:[PORT NUMBER]
where [PORT NUMBER] is the port number set in server.js (probably 9000)