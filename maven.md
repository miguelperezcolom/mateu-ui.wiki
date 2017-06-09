## crear arquetipo (plantilla)

en el directorio /Users/miguel/Documents/mateu/testarquetipo1/testarquetipo1cliente

    mvn archetype:create-from-project
    cd target/generated-sources/archetype
    find . -name ".iml" -exec rm -rf {} \;
    find . -name ".idea" -exec rm -rf {} \;
    mvn install


## otros






