### Prerequsities for the Team Member Machine

1. Docker should be installed.
2. Nodejs should be installed.
3. Git Bash or any terminal that supports Docker and be able to run sh files should be present.
4. Recommended ide is vscode.

### Team Responsibilities
1. Sending updates to the submodules of the project.
2. Getting updates from the submodules of the project.
3. Integrating the submodules.

### Team Workflow for Development
1. Switch to the <b>dev</b> branch.
2. <code>git checkout -b <feature_name/bug_name></code> to create a new feature/bug branch.
3. Switch to the feature/bug branch.
4. Work on this branch until the feature/bug finished.
5. Create a PR to the <b>qa</b> branch.
6. GOTO Step 1

### Team Workflow for Adding New Submodules
1. Switch to the <b>master</b> branch.
2. git submodule add -b master <git_address_of_the_submodule>
3. git commit -m "add new submodules"
4. git push origin master
5. git checkout dev
6. git merge master
7. git push origin dev

### Team Workflow for Getting Updates from the Submodules
1. Switch to the <b>dev</b> branch.
2. <code>git checkout -b {get-updates-from-submodules-desc}</code> to create a new branch.
3. Switch to the new branch.
4. <code>git submodule foreach git checkout master</code>
5. <code>git submodule foreach git pull origin master</code>
6. <code>git add .</code>
7. <code>git commit -m "get latest updates from submodules"</code>
8. <code>git push origin {get-updates-from-submodules-desc}</code>
9. Create a PR to the <b>qa</b> branch.

### Team Workflow for Sending Updates to the Submodules
1. Switch to the <b>dev</b> branch.
2. <code>git checkout -b {send-updates-to-submodules-desc}</code> to create a new branch.
3. Switch to the new branch.
4. <code>git submodule foreach git checkout dev</code>
5. <code>git submodule foreach git pull origin dev</code>
6. Make your changes in the submodules.
7. <code>git submodule foreach git add .</code>
8. <code>git submodule foreach git commit -m "send changes to the submodules"</code>
9. <code>git submodule foreach git push origin dev</code>
10. Wait till all submodules integrate the changes to their master branches. When all confirms the changes
11. <code>git add .</code>
12. <code>git commit -m "latest updates sent to submodules"</code>
13. <code>git push origin {send-updates-from-submodules-desc}</code>
14. Create a PR to the <b>qa</b> branch.