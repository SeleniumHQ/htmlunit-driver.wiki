update the dependency version of htmlunit.

update the pom version to match htmlunit:

    mvn versions:set -DnewVersion=2.26

commit and tag:

    git commit -am "releasing 2.26"; git tag 2.26; git push

deploy to maven central:

    mvn deploy

log into sonatype nexus and deploy the jar - https://oss.sonatype.org/index.html#stagingRepositories

update the pom to the next snapshot version:

    mvn versions:set -DnewVersion=2.27-SNAPSHOT

commit the new version and then push and push tags:

    git commit -am "bumping to 2.27-SNAPSHOT"; git push

deploy the javadoc to gh-pages:

    mvn javadoc:javadoc scm-publish:publish-scm

upload `jar-with-dependencies` to [releases](https://github.com/SeleniumHQ/htmlunit-driver/releases).

change the `README.md`