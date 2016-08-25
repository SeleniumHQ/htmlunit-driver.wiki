update the dependency version of htmlunit.

update the pom version to match htmlunit:

    mvn versions:set -DnewVersion=2.24

commit and tag:

    git commit -am "releasing 2.24"; git tag 2.24;

deploy to maven central:

    mvn clean source:jar javadoc:jar deploy -P sign -P default

log into sonatype nexus and deploy the jar - https://oss.sonatype.org/

update the pom to the next snapshot version:

    mvn versions:set -DnewVersion=2.25-SNAPSHOT

commit the new version and then push and push tags:

    git commit -am "bumping to 2.25-SNAPSHOT"; git push; git push --tags

deploy the javadoc to gh-pages:

    mvn javadoc:javadoc scm-publish:publish-scm