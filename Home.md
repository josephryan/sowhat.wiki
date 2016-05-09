[sowhat](https://github.com/josephryan/sowhat) is maintained by: Sam Church, Joe Ryan, and Casey Dunn.  This document outlines our workflow:

## Development workflow 

- Create an [issue](https://github.com/josephryan/sowhat/issues) describing the change(s) to be made (if one does not exist already)
- Create a feature branch off of the [Development](https://github.com/josephryan/sowhat/tree/Development) branch that is named according to the feature (eg, issue-28)
- Work on the branch, checking https://travis-ci.org/josephryan/sowhat/builds after each push (the tests take about 5 minutes to run, since it has to built and boot a virtual machine)
- As you work on the branch, add tests for the new feature. 
- Once everything is passing (the new tests and the old ones) merge into [Development](https://github.com/josephryan/sowhat/tree/Development). Don't merge if any tests are failing.
- Send out notification to the team before merging into [master](https://github.com/josephryan/sowhat) using a [pull request](https://help.github.com/articles/using-pull-requests/). Allow at least 24 hours for a response.
- At release, merge [Development](https://github.com/josephryan/sowhat/tree/Development) into [master](https://github.com/josephryan/sowhat).

## Useful commands for making new branches
<pre>
git clone https://github.com/josephryan/sowhat
git checkout -b issue-28
git branch
# make changes, git add, git commit, etc.
git push origin issue-28
</pre>

## Testing subroutines
_hasn't been merged into master yet_ 
<pre>perl t/test_subs.pl sowhat extras</pre>
