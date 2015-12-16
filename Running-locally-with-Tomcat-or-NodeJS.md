The following steps were performed using IntelliJ, these can easily be replicated in another IDE.

You must have the following installed on your machine
* Java 1.6+
* Maven 3.0+
* NodeJS https://nodejs.org/en/

### Step 1

1.0 Clone the git repository, for this example I have cloned it to the directory C:\Developer\interactive-maps-workspace\interactive-maps.   
1.1 Open the project in ItelliJ.

### Step 2

2.0 Install node by running the command npm install in your project directory  
C:\Developer\interactive-maps-workspace\interactive-maps>npm install

You should see a node_modules directory created in the root directory.

### Step 3

3.0 Install bower by running the command bower install once again in your project directory  
C:\Developer\interactive-maps-workspace\interactive-maps>bower install  

You should see a bower_components directory created in the root directory.

### Step 4 

### NodeJS

4.0 In IntelliJ from the file menu select "Run" --> "Edit Configurations"   
4.1 Click on the green plus sign, click on Node.js
4.2 Enter a name for your config, e.g. Node  
4.3 In the Configuration tab click on the box to select a file next to "Javascript file:", and select "server.js" from the root of your interactive-maps directory  
4.4 Click on the Browser/Live Edit tab  
4.5 Select the browser you wish to use and in the text box enter "http://localhost:3000/interactive-maps/index.html#/"  
4.6 Click on Apply then Ok  
4.7 Click the Play sign and the Node server will start and the application will launch in your browser  

### Tomcat

Configure Tomcat  
4.0 In IntelliJ from the file menu select "Run" --> "Edit Configurations"   
4.1 Click on the green plus sign, click on Tomcat Server then mouse over the arrow and select Local  
    You should now be on the Server tab   
4.3 Enter a name for your config, e.g. Local  
4.4 Click on Configure, browse to your tomcat installation and click ok, in this instance C:\Developer\Apps\apache-tomcat-6.0.37_x86-64  
4.5 In the "before launch: Make" section click on the green plus sign then select "Build Artifacts", select "interactibve-maps:war exploded"  
4.6 In the Open Browser textbox enter "http://localhost:8080/interactive-maps/index.html#/"
4.7 Click on the Deployment tab  
4.8 Click on the green plus sign and select "Artifcat", select select "interactibve-maps:war exploded"  
4.9 In the Application context enter "/interactive-maps/"  
4.10 Click on Apply then Ok  
4.11 Now on the top right hand corner, you will see your config name appear with a Play sign next to it  
4.12 Click the Play sign and the Tomcat will start and the application will launch in your browser  