To apply bug fixes to both master and release-cism2.1:

1. Make the branch off of a commit that exists on both master and release-cism2.1. One such commit is a5b85317ebc38bdea7d4bf34c9f0a47d1c6e9ac8 - which is the commit on master from which the release-cism2.1 branch originated.

2. Merge bug-fix branch into master

3. Merge bug-fix branch into release-cism2.1

4. Rebase bug-fix branch onto release-cism2.1-nohist, then merge it into that branch

5. Make sure that release-cism2.1-nohist is still identical to release-cism2.1 (a git diff between those branches should show no diffs)