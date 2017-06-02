First you will have to create a new project using our maven/gradle archetype:

    mvn -B archetype:generate -DarchetypeGroupId=com.vaadin -DarchetypeArtifactId=vaadin-archetype-application -DarchetypeVersion=8.0.6 -DgroupId=org.test -DartifactId=vaadin-app -Dversion=1.0-SNAPSHOT
    cd vaadin-app
    mvn package mateu-ui:run

This will run the hello world app.

From this pint you only have to create your own app from it.

##Development flow

The usual development flow is explained here:




Once you have created your project add your own menus, views, etc to the app and run / debug as many times as needed using the provided plugin.

    mvn mateu-ui:debug


Then create the war and, optionally, deploy it to a servlet container.

    mvn deploy  


