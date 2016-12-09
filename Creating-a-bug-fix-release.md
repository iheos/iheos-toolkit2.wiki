This needs to be formalized, but for now...

This assumes that master is at 4.1.1 and develop is at 4.2.0-SNAPSHOT.  You need to generate a bug fix release.

You created a new branch off master for the bugfix work. Now that you are happy with the fix, update the version to 4.1.2 (master is at 4.1.1) on your bugfix branch. The version update must be a separate isolated commit. You will see why soon. Merge your bugfix branch back onto master, retest and generate the release. 

Things that should have happen along the way...

When you merged back onto master the bugfix branch should have been deleted. 

All of the commits that were made on the bugfix branch should be cherry picked onto develop. This ensures that the fix is propagated into future releases. EXCEPT that the commit containing the version update is not cherry picked to develop. Develop version is still 4.2.0-SNAPSHOT. We are not changing that.

Retest develop to make sure that the bug fixes work here and that they didn't break anything else on develop. 

## Some details

The scripts to manage releases are in the top directory of the repository.  Several of these scripts only work on Unix machines (Mac and Linux).

Key scripts are:

**update-version.sh** - Use as 

    bash update-version.sh new-version

where new-version is the version you want to set.  Examples are 4.3.1 or 4.3.1-SNAPSHOT

**build-release.sh** - Use as

    bash build-release.sh

Before running this do:

    mvn clean install

This script will take the clean build, build the javadocs and home page resulting in the file

    xdstools2/target/xdstools4.war

This file must be renamed for the version (something like xdstools4-4.1.3.war) so that it is ready for upload to GitHub.