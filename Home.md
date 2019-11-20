# Install
## Prerequisites
### You need git
https://git-scm.com/download/linux

### You need JDK 7
https://www.azul.com/downloads/zulu-community/?&architecture=x86-64-bit&package=jdk  
`sudo dpkg -i <the .deb file you just downloaded>`

### You need SDKMAN (to manage Grails versions)
https://sdkman.io/install

### You need Grails 2.3.4
`sdk install grails 2.3.4`

### You need MariaDB 10.4
https://mariadb.com/kb/en/library/installing-mariadb-deb-files/

### You need IntelliJ IDEA Ultimate
https://www.jetbrains.com/idea/download/#section=linux

### Setup datastore
Create a directory `elaastic-questions-repo` where you have write access.

### Setup database
`sudo mysql`  
```SQL
CREATE DATABASE `tsaap-notes`; 
CREATE USER `tsaap`@`localhost` IDENTIFIED BY `tsaap`;
GRANT ALL ON `tsaap-notes`.* TO `tsaap`@`localhost`;
```

### Open the project
Run IntelliJ and import the project.  
When you are asked the JDK to use, select JDK 1.7.  
Where you are asked where is Grails SDK, choose the directory `/home/<username>/.sdkman/candidates/grails/2.3.4`.  
Modify the `elaastic-questions/grails-app/conf/Config.groovy` file to set the `tsaap.datastore.path` property (for each environment you want to use) to the directory `elaastic-questions-repo` you created before.  
Aaaaaand... That's it, click on the green ▶ button to run the project. Once it is ready, your web browser should automatically open the right URL.
