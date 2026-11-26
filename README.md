# buildanddelete

A small Java 17 Maven app with a Jenkins pipeline. The pipeline calls
`buildAndArchiveJava()` from the `jenkins-library` shared library, archives the
packaged JAR, and removes the workspace when the run finishes.

The Jenkins agent needs Java 17 and Maven. Configure a Jenkins global shared
library named `jenkins-library` that points to the `Emoo97/jenkins-library`
repository, then create a Pipeline job for this repository using its `Jenkinsfile`.
