1. Update the dependency version of htmlunit.

2. Update the pom version to match htmlunit:

        mvn versions:set -DnewVersion=2.28

3. Remove `<repositories>` from `pom.xml`

4. Commit and tag:

        git commit -am "releasing 2.28"; git tag 2.28; git push

5. Deploy to maven central (`clean` is a must to avoid Eclipse/maven conflicts):

        mvn clean deploy

6. Log into sonatype nexus and deploy the jar - https://oss.sonatype.org/index.html#stagingRepositories

7. Deploy the javadoc to gh-pages:

        mvn javadoc:javadoc scm-publish:publish-scm

   You may need to:

        git config --global commit.gpgsign false

8. Run

        mvn compile assembly:single

   and upload `htmlunit-driver-x.y-with-dependencies.jar` to [releases](https://github.com/SeleniumHQ/htmlunit-driver/releases).

9. Update the pom to the next snapshot version:

        mvn versions:set -DnewVersion=2.29-SNAPSHOT

10. Change the `README.md`

11. Commit the new version and then push:

        git commit -am "bumping to 2.29-SNAPSHOT"; git push

