This page is provided as a resource to help build the cql-engine project. Additionally, this page will provide steps for importing your project into IntelliJ (sorry Eclipse users, you're on you own =) ).

# Steps for building the project
1. Clone the repository somewhere in your file system:

   `$ git clone https://github.com/DBCG/cql_engine.git`

2. Move to root directory of project:

   `$ cd cql_engine`

3. Build the project:

   `$ gradle build` (if you have Gradle installed on your system)

   OR

   `$ gradlew build` (if you don't have Gradle installed)

If the build is successful, you will see something like the following:
![Successful Build](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/build-console.png)

Please post any problems you have building the project [here](https://github.com/DBCG/cql_engine/issues/new).

# Importing the project into IntelliJ

1. Complete the Steps for building this project above.

2. Open IntelliJ (this example uses IntelliJ IDEA 15.0.1 Community Edition)

    ![IntelliJ Welcome Screen](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/intellij-home.png)

3. Select "Import Project" in the Welcome screen.

    ![Import](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/intellij-import-select.png)

4. In the "Select File or Directory to Import" dialog box, navigate to where you cloned the cql-engine repository and select "OK".

    ![Select File](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/intellij-import-dialog.png)

5. In the "Import Project" dialog box select the "Import project from external model" radio button and select "Gradle". Hit "Next".

    ![Gradle Model Import](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/intellij-import-gradle.png)

6. Hit "Finish".

    ![Import Finish](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/intellij-import-gradle-finish.png)

7. IntelliJ will now build the cql_engine project info.

8. In the "Gradle Project Data to Import" dialog box, select all three modules and hit "OK".

    ![Project Modules](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/intellij-import-gradle-data.png)

9. The project should now be imported! Have fun!

    ![Imported Project](https://raw.githubusercontent.com/DBCG/cql_engine/master/cql-engine/src/main/resources/img/intellij-cql-engine-project.png)

**Note**: For some reason, sometimes IntelliJ doesn't load the SDK, which causes errors. Navigate to File > Project Structure, select "Apply" and "OK" should resolve this issue.