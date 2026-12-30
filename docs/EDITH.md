# Local verification with E.D.I.T.H.

On a Mac with E.D.I.T.H. installed, run `edith plan` from the repository root. It reads the cached default branch. Refresh `origin/main` first. A plan lists checks without running them.

Run the project checks for the affected files and record the commands, results and omissions on the pull request. If the required checks are unclear, stop before merging.

Keep all required project checks, reviews and release approvals. Missing results are a hold. Local success alone never authorizes a merge or deployment.
