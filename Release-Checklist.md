TODO: This contains old and invalid information.  Please ignore, it needs updating.

###Steps to release the next project
### Step-by-step guide (to be reviewed)
1.Create branch Release_x.y in our repo.  
2.Remove all code not ready for release (especially all of experiments)  
3. Adapt CMakelist.txt files to reflect the removals  
4. Build and test code, preferable on all platforms
5. Update THANKS file along with (if needed) NOTICES and LICENSES (remark do not change those lightly!!)  
6. Update README.md  
7. Copy build instructions from Wiki and add as BuildInstruct.md  
8. Clone branch in new directory, remove .git and make zip file (name: corinthia_release_x.y_incubating.zip)  
9. Sign release with your apache key (pgp -ba corinthia_release_x.y_incubating.zip)  
10. Generate SHA5 and MD5 checksums (name corinthia_release_x.y_incubating.<checksum>)  
create a directory Release_x.y in https://dist.apache.org/repos/dist/dev/incubator/corinthia
11. add .zip, .asc, .sha5, .md5 to directory and commit (svn)  
12. Call PRE-VOTE (min. 7 days) to allow all of the team to test the release (without having to rerun the vote)  
13. Make changes to Release_x.y branch as required, remember to do it in parallel on master, and generate/commit new files  
14. When everybody is happy with the release candidate, call for a Release vote (no veto, min. 72 hours).
15. Summarize the vote, vote and, be happy!
  