# So first, we need to install `maven` and `java` from this link 
https://maven.apache.org/download.cgi
<br>
https://www.oracle.com/java/technologies/downloads/#jdk19-windows 

## After finish install java  
Maven zip file unzip to c drive

### Once finish install and unzip
![image](https://user-images.githubusercontent.com/115517864/202237388-16129c32-80fc-4c7f-995d-4a60edd59303.png)

### Then click on environment variables
![image](https://user-images.githubusercontent.com/115517864/202237959-e69db9ea-ab55-4265-ab43-3e5776f29ab3.png)

### So for the next step is create a new `Java_HOME` and `MAVEN_HOME` with the file location that you install 
![image](https://user-images.githubusercontent.com/115517864/202238475-a578d298-850b-4de7-8903-cbd3d6fbf838.png)

### So after add the JAVA_HOME and MAVEN_HOME, you need to add the address in `Path`
![image](https://user-images.githubusercontent.com/115517864/202238954-886449ea-39e3-4d9b-95fd-e3930bf9d72a.png)

![image](https://user-images.githubusercontent.com/115517864/202239218-d42d3d30-342a-4f24-b899-498c1d357a2b.png)

### Once done all the setting then goto open `CMD` and type in the location of your project 
![image](https://user-images.githubusercontent.com/115517864/202239710-2e904df0-addd-4468-a982-7d7b99ccb7fa.png)

### After type in the location , now type in this command prompt and it will start downloading necessary dependencies and generate the report 

The generated report will be located at `demo\target\site`
![image](https://user-images.githubusercontent.com/115517864/202240440-ace62699-d58e-4b17-9e02-a9e4bb6f20ef.png)

### Finally you will get a surefire-report already.
![image](https://user-images.githubusercontent.com/115517864/202240867-504fbd24-2b9d-4e41-9e37-008e8b273998.png)

