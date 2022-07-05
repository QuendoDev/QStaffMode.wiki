![API](https://media.discordapp.net/attachments/689248760437538845/993672819835674704/API.png)

# Getting the API on your project.

- First of all is cloning the git repository in your pc, so open a cmd window or a git bash in the folder where you want to clone it and then write this command:

  > git clone https://github.com/QuendoDev/QStaffMode.git

- Once you got it, you have to get into de git repository folder, and execute the `mvn clean install` command.
- Now you have to put the api as a dependency in your maven project, so open `pom.xml` and add:

```xml
  <dependency>
       <groupId>com.quendo</groupId>
       <artifactId>qstaffmode-api</artifactId>
       <version>1.2.0</version>
       <scope>compile</scope>
  </dependency>
```

- With the dependency loaded, now you can start using the API. First of all, create an instance of the QStaffModeAPI class, in the example I will use the onEnable method of the main class of a JavaPlugin, but you can make it wherever you want (not recommended to create lot of instances, just create one and access it with a getter).

```java
  public class Example extends JavaPlugin {
       
        @Getter private QStaffModeAPI qstaffmodeAPI;

        public void onEnable () {
                this.qstaffmodeAPI = new QStaffModeAPI (this);
        }
  }
```

- Now if you call your `getQstaffmodeAPI()` method, you will have access to all the posible functions of the API.