# Source Code Management
## General Organisation
* master is for the day-to-day development, i.e. the version in master is a work-in-progress version;
* whenever a work-in-progress version is judged as stable enough, it can be:
  1. tagged
  2. branched if some bug-correction is required for the delivered version.

## How to Make a New Delivery

### Check that All the Code is Committed

#### Command Line
1. in the directory you installed Corese, run the command `git status`.
2. Check that:
  * there is no modified file remaining. If that is the case, commit them.
  * if there are untracked files, should they be added to the source code repository?
    * if the answer is yes, then use `git add` and `git commit`;
    * if the answer is no, consider to add the files in `.gitignore` so that they are no more displayed 
  
### Make an Annotated Tag  