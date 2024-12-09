[
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="images/geode_dark.svg?raw=true&sanitize=true"/>
        <img src="images/geode.svg?raw=true&sanitize=true" alt="geode_logo" width="70%"/>
    </picture>
](https://www.geode.energy/)

1. <a href="#getting-started">Getting Started</a>
1. <a href="#uploading">Uploading</a>
1. <a href="#issues">Issues</a>

Essentially, data management is maintaining the files and directories in the project.  Most common operations are to add new files, remove old unsed files and organize them into directories.

<a id="getting-started" />

## Getting Started

If you have been asked to participate in managing the data in this repository you will need to have a user account on github.com.  Please never share your password or use a shared account.

<a id="uploading" />

## Uploading

There are several ways you can upload files in GitHub.  This guide will focus on using the built-in moderation flow on github.com which can be used in any browser.  This approach is the easiest, and takes the least amount of space.  Fundamentally, all approaches use the basic moderation steps built into GitHub.  Fork the project, make local changes, submit a pull request.  
NOTE: Please only submit pull requests if you have been asked to help manage files for this project.

0. Start by forking the project.  Forking a project will make a copy of it under your user account where you can make modifications to the files.  Once you fork the project once, you can re-use the same local copy for all future change requests.

> ![screenshot-select-fork](images/screenshots/select_fork.png?raw=true "Create Fork Step 1")

> ![screenshot-create-fork](images/screenshots/create_fork.png?raw=true "Create Fork Step 2")

Once created, you will be on a local copy of the project on your own account with whatever name you gave when creating (first circle).  You will also have a quick link back to the main project (second circle). And last, you will have a message indicating your copy's state from the main repo (third circle).

> ![screenshot-fork-info](images/screenshots/fork_info.png?raw=true)

1. Make sure your local copy is current by pulling any changes.  If your copy is out of date click the sync fork button.

> ![screenshot-fork-sync](images/screenshots/fork_sync.png?raw=true)

2. Get the folder structure and files orgainized on your machine following the [The File and Directory Guidelines](File-and-Directory-Guide).  

> ![screenshot-files-structure](images/screenshots/files_structure.png?raw=true)

3. In your refreshed local copy, click on the upload files button.

> ![screenshot-files-upload-select](images/screenshots/files_upload_select.png?raw=true)

4. Drag and drop your folder into the box or select it using the link.  GitHub will add all subfolders and files found in the folder as well as the dropped or selected folder.  In this case, I am going to drop the oil folder from the structure shown above in step 2.

> ![screenshot-files-upload-drop](images/screenshots/files_drop.png?raw=true)

Then click commit to add the files to your local copy.

> ![screenshot-files-upload-commit](images/screenshots/files_commit.png?raw=true)

5. You should then see your files and a message saying your copy is one version ahead of the main repo (circle 1).  Click the contribute button, then open pull request button. (circle 2).

> ![screenshot-pull-request-open](images/screenshots/pull_request_open.png?raw=true)

6. Verify you are requesting to merge your changes into the main branch and you have a message that is green stating that you are able to merge (Circle 1).  Make sure you have a good title (Circle 2).  And last click the Create pull request button (Circle 3).

> ![screenshot-pull-request-create](images/screenshots/pull_request_create.png?raw=true)

If all goes well, moderators will merge in your changes.

<a id="issues" />

## Issues

You will get feedback from moderators if they need you to make changes.  Moderators will be looking for a folder naming convention that helps organize the different data files to be more meaningful.  They will also be making sure only certian types of files are accepted.  For example, no executable files like .exe, .bat, or .sh.  If you are asked to make changes simply refresh your copy  and follow the same process above again and re-issue your pull request.  Please remember to have a friendly tone and be patient.  Many moderators are volunteering their time or also doing their main job.  See [The File and Directory Guidelines](File-and-Directory-Guide) for the main things moderators will be validating.
