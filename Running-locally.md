### Step 1

Clone the git repository, for this example I have cloned it to the directory C:\Developer\interactive-maps-workspace\interactive-maps

### Step 2

Install node by running the command npm install in your project directory  
C:\Developer\interactive-maps-workspace\interactive-maps>npm install

You should see a node_modules directory created in the root directory.

### Step 3

Install bower by running the command bower install once again in your project directory  
C:\Developer\interactive-maps-workspace\interactive-maps>bower install  

You should see a bower_compenents directory created in the root directory.

### Step 4

Configure Tomcat
In IntelliJ from the file menu select "Run" --> "Edit Configurations"   
Click on the green plus sign, click on Tomcat Server then mouse over the arrow and select Local  
You should now be on the Server tab   
Enter a name for your config, Local  
Click on Configure, browse to your tomcat installation and click ok, in this instance C:\Developer\Apps\apache-tomcat-6.0.37_x86-64  
In the "before launch: Make" section click on the green plus sign then select "Build Artifacts", select "interactibve-maps:war exploded"  
In the Open Browser textbox enter "http://localhost:8080/interactive-maps/index.html#/"
Click on the Deployment tab  
Click on the green plus sign and select "Artifcat", select select "interactibve-maps:war exploded"  
In the Application context enter "/interactive-maps/"  
Click on apply then ok  
Now on the top right hand corner, you will see your config name appear with a Play sign next to it  
Click the Play sign and the Tomcat will start and the application will launch in your browser  