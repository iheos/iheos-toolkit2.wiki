Now that release v4.0.0 is released we have to manage commits a little more formally.  Basically there are two kinds of commits:  new features and bug fixes.  Here are the basic rules:

1. New features are developed on feature/* branches as we have been doing.  If you are working on two features please keep them separate. By keeping them separate you don't have to guess ahead of time which one will be ready for release first.

2. Do not mix feature work and bug fixes.  

What is the difference? If you are fixing something that is not right, whether it has been reported or not, it is a bug fix.  

3. Each bug worked on is recorded in the github tracker.  The commit that fixes it should have its comment start with:

   Fixes #234 - comment

With this format, git will automatically mark the event as completed when this commit is moved to the master branch.

4. New feature branches are created off of develop as we have been doing.  When new features are moved to master to be released they increment the second number in the version (v4.3.0, v4.4.0 etc.)  

5. A new feature branch can include bug fixes.

6. Releases that only fix bugs increment the third digit (4.1.2 vs 4.1.3).

7. Commit messages - this is the important part - With each release comes release notes. The only documentation I have to generate release notes from is your commit messages.  In writing them think about the user of the tool as the audience, not yourself or me.  It would help me a lot if commit messages could be copied directly into the release notes.

8. While new features get merged onto develop branch for later release, bug fixes go on private branches.  The current release is 4.1.0.  If I had to prepare a bug fix release (4.1.1) I would create a bug fix branch off of master, probably call it bugfix/4.1.1.  The bug fix(es) would be done their.  When ready they would be merged twice.  1) onto master for generating the 4.1.1 release and 2) onto develop so the bug fix is included in future releases.

I can create the bug fix branches for folks and do the merges as I've done in the past.