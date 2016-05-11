## Cleaning up Will's branch

This is the *--oneline* log on *master*:

~~~~ console
% git log --oneline
84fab78 Remove reference to the cavern
4c01d4a Change the atmosphere and enhance text presentation
5b928e3 Conclude the scene with a curse
d6dc7bc Fix spelling
967c24e Add a touch of superstition to the dialog
90e7255 Continue that brillant withc dialog
ff3bae8 Start a new play, Macbeth
~~~~

**Challenges**

1. Examine the commit `4c01d4a`. It contains two unrelated changes: a
scenery indication and an atmosphere change.  Use `git rebase -i`
to `edit` this commit and split it in two distinct commits.

2. The commit `d6dc7bc` is actually a part of `90e7255`, whose
commit-message is misspelled.  Use `git rebase -i` to merge
commit `d6dc7bc` into `90e7255` and *reword* that commit
message to fix its spelling.

Note that after step 1, the tip-commit looks like `84fab78` but has
another SHA1.  This is because these two commits have distinct
parents, and are therefore distinct commits.


## Cleaning up agent's cut

This is the *--oneline* log on *agents-cut*:

~~~~ console
% git log --oneline
7b3ac9d Recenter on the english market
26de4f4 Use german spelling to reach the german market
ccbcb97 Cut down the number of witches
ff3bae8 Start a new play, Macbeth
~~~~

**Challenges**

3. Examine the commit `ccbcb97`. The agent made comments in the file,
but these actually belong the commit-message.  Rewrite `ccbcb97` so
that the comments appropriately show-up in the commit-message instead
of the file.

4. Because of the rewrite occuring in 3, commits `7b3ac9d`
and `26de4f4` were replaced by two new commits, say *a*
and *b*.  These two commits cancel each other, and the agent feels
it is not useful to merge them.  Remove them from the
branch *agents-cut*.


## Merge the three branches

Each branch has been washed and now consists of useful and relevant
commits, which can stand the test of history. It is time for a merge.

**Challenges**

5. Prepare a branch *integration*, forking off *master*.
6. Merge the branch *directors-cut* into *integration*.  To resolve
conflicts, keep the version of the director.
7. Merge the branch *agents-cut* into *integration*.  To resolve
conflicts, let each of the witches talk in turn: 1, 2, 3, 1, 2, 3, …
