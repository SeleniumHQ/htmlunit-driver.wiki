1. Update the dependency version of htmlunit.

2. Ppdate the pom version to match htmlunit:

        mvn versions:set -DnewVersion=2.26

3. Remove `<repositories>` from `pom.xml`

4. Commit and tag:

        git commit -am "releasing 2.26"; git tag 2.26; git push

5. Deploy to maven central:

        mvn deploy

6. Log into sonatype nexus and deploy the jar - https://oss.sonatype.org/index.html#stagingRepositories

7. Update the pom to the next snapshot version:

        mvn versions:set -DnewVersion=2.27-SNAPSHOT

8. Commit the new version and then push and push tags:

        git commit -am "bumping to 2.27-SNAPSHOT"; git push

9. Deploy the javadoc to gh-pages:

        mvn javadoc:javadoc scm-publish:publish-scm

10. Upload `jar-with-dependencies` to [releases](https://github.com/SeleniumHQ/htmlunit-driver/releases).

11. Change the `README.md`