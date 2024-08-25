# Overview

In this wiki, we will describe the proper way each team member should work with Git and Github and explain briefly our team's review process. Moreover, this page will include actual useful git commands, how to deal with some unexpected issues such pushing sensitive data to our remote repo and useful guide for the review process. 

By the end of this document, a team member would know how to properly contribute to our project.

# GitHub workflow

## 1. Clone Directory to your work environment
```
$ git clone https://github.com/bazakeliad/App-Development-Project.git
(Enter your Github's Username and Password)
```

## 2. Create your work **branch**
```
$ git checkout -b <git-issue-number>-<name>
```
(Please note the our branch naming convention is as follows: `<issue-number>-<name>`)

Make sure to verify you are working on the most recent version of our repo by pulling the remote repo again:
```
$ git pull origin main  <-- when you are on your new work branch
```

## 3. Add necessary feature according to your issue

In this stage, your coding journey starts. Add your feature in your local repo and complete your task's DOD. Make sure you are following our development standards, our coding conventions and general best practices.

Verify no sensitive information is in your code base prior to moving on. Use the `.gitignore` file to make sure git won't stage or commit sensitive data.

## 4. **Push** changes

 1. See files which were changed/created compared to the original cloned repo (in Red)
```
$ git status 
```

2.  See actual inline changes made in repo files
```
$ git diff   <-- (can use --staged flag if you already ran the "$ git add" command)
```

3. Stage only needed files for Commit
```
$ git add <directory/filenames> 
or 
$ git add --all  <-- (to add all files)
```

4. Verify all needed files are staged (In Green)
```
$ git status
```

### Important! Again, please verify no sensitive content is being staged/commited or pushed. 
#### If already staged, to remove run:
```
$ git reset HEAD -- path/to/file
```

5. Commit Changes
```
$ git commit
```
A text editor will open where we will write our commit message in the following structure:
```
<Subject>

<Description>

<Issue and External References>
```
**The first line of the message is the subject, intended to describe the commit briefly. Thus, this serves as a title for the commit.** Therefore, it should be clear and concise. **(50 Characters max)**

**The description provides more detailed information about the changes made.** Usually, we need more than one sentence to write a good description. Explain **why** the change was made. For big PRs, describing your changes in a bullet point list can be helpful for your reviewer. 

In the last section, we will provide a **link** to our issue or any extra links that can be helpful for future reference or helpful to the review process.

You can read more here on how to properly write your commit message [here](https://www.baeldung.com/ops/git-commit-messages)
####  If sensitive content was already committed, to remove from commit run:
```
$ git restore --staged path/to/unwanted_file
$ git reset HEAD -- path/to/file
```

 6. Push changes to remote repo
```
$ git push origin <local-work-branch-name>
```

## 5. Create a **Pull Request** 
	1. Go over to `Pull Request` tab
	2. Select `Create Pull Request`
	3. Select `base: main`  and `compare: <work-branch-name>`
	4. Create the PR, Go over and verify pushed changes and make sure there are no conflicts.
	5. Assign One Team member for Review
	6. Move your issue to the Review tab in our team's kanban board

Important: If sensitive content has been pushed to git, we will need to re-generate the content again and deprecate the old content. For example, if an API key has been pushed to the remote repo, we will need to regenerate a new API key, use it instead and disable the old one.

## 6. **Code review** by at least one other team member

One team member will be selected to review their mate's PR. 
The reviewer should check the following:
1. Verify that the code is following our **best practices** and **development standards**.
2. The code is **readable** and understandable with sufficient comments.
3. **Re-running** their teammates work branch
4. Finding **bugs** and test edge cases which may not been addressed.
5. Verify other features have not been broken.
All review findings will be written down in the PR. At the end, the reviewer will approve the PR when all his review points are addressed.

## 7. Address review notes
	1. Go back to your cloned repo and work branch
	2. Fix code 
	3. Push Review changes 
	4. Response to your review notes

## 8. Merge PR, delete source work branch and squash commits if needed.
At this point your PR should be approved and review notes are answered/fixed. Now, we can merge the PR.
In most cases, to keep our repo clean and organized, we will want to delete our source work branch. We can do that by selecting the `remove source branch at merge` checkbox when merging the PR or Going to the All Branches tab and deleting the branch manually.
