First you will have to create a new project using our maven/gradle archetype:

    mvn -B archetype:generate -DarchetypeGroupId=com.vaadin -DarchetypeArtifactId=vaadin-archetype-application -DarchetypeVersion=8.0.6 -DgroupId=org.test -DartifactId=vaadin-app -Dversion=1.0-SNAPSHOT
    cd vaadin-app
    mvn package mateu-ui:run

This will run the hello world app.

TODO: añadir pantallazo

From this point you only have to create your own app from it.

## Development flow


