# Source Checks

## S.1: Verify that Java source compiles.

Method

    $ mvn -f ./tool_files/maven_3_3_9/bayou/pom.xml compile

Assert no errors or warnings.

## S.2: Verify that Java source passes unit tests.    

    $ mvn -f ./tool_files/maven_3_3_9/bayou/pom.xml test

Assert all tests pass.

## S.3: Verify Copyright applied to source files.

Ensure all non-empty files have the Apache License applied. 

Method

    $ grep -r -L Copyright ./src/ | grep -v .json | grep -v /__init__.py | grep -v /.gitignore| grep -v /src/main/resources/model/ | grep -v /README.md | grep -v /src/main/resources/artifacts/

Ensure result is empty.