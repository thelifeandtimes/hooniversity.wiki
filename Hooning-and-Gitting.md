This is just some personal documentation for how to track hoon programs, version control and sharing using github, and moving files around from directory to pier and such.

From a workflow perspective, the best path for creation is as follows:
1. Create your .hoon file directly in your dev ship. The reason for doing this is because it will make it easy to `|commit %home` changes into your ship for testing, but not every minute change needs to be tracked or committed to github.
2. Once you are at a state which warrants a version control save, use the following command to copy the .hoon file to the git repo:
`rsync -uaP  "source/" "destination/"`
   - `rsync` calls the rsync program, duh.
   - `-u` is the 'update' command, which means that files in the destination directory which are newer will not be overwritten.
   - `-a` is the 'archive' command, which does recursive saves that I don't fully understand but should maintain lots of history
   - `-P` is the partial command, which will allow partial file transfers, making subsequent rsyncs quicker.
   - `source/` with a trailing backslash will sync everything within a directory, but not the directory itself. dropping the trailing backslash will sync the source directory folder itself into the destination directory as well.
   - `source/filename.*` will sync just a copy of the named file. `*` represents any type of file type, but when syncing a hoon file, your filename should end with `.hoon`.
   - additional command parameters can be found here: https://www.computerhope.com/unix/rsync.htm
3. After copying the file into the appropriate local repository location, ~/devurbit/hooniversity/* follow the typical git commands
   - `git status` to ensure files have been added into the repo
   - `git add .` to add any changed files into the git system
   - `git commit -m "<add commit comments here>"` to commit and provide comments to code changes
   - `git push` to push the github.com/thelifeandtimems/hooniversity repo

By following this process, files can be worked on in a fluid manner and not overly administrated, but can also be easily tracked in github and pulled to other ships as (/if) needed.