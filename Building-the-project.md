This page is provided as a resource to help build the cql-engine project. Additionally, this page will provide steps for importing your project into IntelliJ (sorry Eclipse users, you're on you own =) ).

# Steps for building the project
1. Clone the repository somewhere in your file system:

   `$ git clone https://github.com/DBCG/cql_engine.git`

2. Move to root directory of project:

   `$ cd cql_engine`

3. Build the project:

   `$ mvn clean install`

If the build is successful, you will see something like the following:

![Successful Build](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/build-console.png)

Please post any problems you have building the project [here](https://github.com/DBCG/cql_engine/issues/new).

# Importing the project into IntelliJ

1. Complete the Steps for building this project above.

2. Open IntelliJ - this example uses IntelliJ IDEA 2017.2.2 Ultimate Edition (if you have the community version, that is fine)

3. Select "Import Project" in the Welcome screen.

    ![Import](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/intellij-import-select.png)

4. In the "Select File or Directory to Import" dialog box, navigate to where you cloned the cql-engine repository and select "OK".

5. In the "Import Project" dialog box select the "Import project from external model" radio button and select "Maven". Select "Next".

    ![Maven Model Import](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/intellij-import-maven.png)

6. Configure your Maven build. Select "Next".

    ![Maven Configuration](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/intellij-configure-maven.png)

7. Select Maven project to import. Select "Next".

    ![Maven Project Import](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/intellij-project-to-import-maven.png)

8. Select project SDK. Select "Next".

    ![Maven Project Import](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/intellij-project-sdk.png)

9. Select "Finish".

    ![Import Finish](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/intellij-import-maven-finish.png)

10. IntelliJ will now build the cql_engine project info.

11. The project should now be imported! Have fun!

    ![Imported Project](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/intellij-cql-engine-project.png)