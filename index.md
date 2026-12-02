**How to Create and Publish Your First GitHub Repository**

**Document Version:** 1.0  
**Document Type:** Step-by-Step Technical Tutorial  
**Target Audience:** Beginners, Students, and Aspiring Software Developers  
**Platform:** GitHub  
**Operating System:** Windows 10 and Windows 11  
**Tools Required:** Git for Windows and a GitHub Account

**1\. Introduction**

GitHub is a web-based platform that allows developers to store, manage, and collaborate on software development projects. It uses Git, a distributed version control system, to track changes made to project files. Developers can use GitHub repositories to maintain project documentation, share source code, collaborate with other developers, and showcase their work.

This guide explains how to create a GitHub repository, connect it to a local project folder, and publish project files using Git commands.

By following the instructions, users will learn how to initialise a Git repository, create their first commit, connect to GitHub, and upload their files.

**2\. Prerequisites**

Before starting, ensure that the following requirements are met:

- A computer running Windows 10 or Windows 11.
- An active internet connection.
- A registered GitHub account.
- Git for Windows installed on the computer.
- Access to Windows Command Prompt.
- A basic understanding of navigating folders and creating files.

**Note:** This tutorial uses HTTPS to connect the local repository to GitHub. Git Credential Manager, included with modern Git for Windows installations, can handle authentication through a browser.

**3\. Installing and Verifying Git**

Git must be installed before you can manage repositories using command-line instructions.

**Step 1:** Visit the official Git website:

<https://git-scm.com/install/win>

**Step 2:** Download the appropriate Git for Windows installer.

**Step 3:** Run the installer and follow the installation instructions.

For most beginners, the default installation options are suitable.

**Step 4:** Open Windows Command Prompt.

**Step 5:** Execute the following command:

git --version

Expected output format:

git version 2.x.x

The exact version number depends on the installed release.

If the version number appears, Git is installed and accessible through Command Prompt.

**4\. Creating a Local Project Folder**

Before creating a GitHub repository, prepare a local folder containing the project files.

**Step 1:** Open Command Prompt.

**Step 2:** Create a new project directory:

mkdir "%USERPROFILE%\\Documents\\MyFirstProject"

**Step 3:** Navigate to the project directory:

cd /d "%USERPROFILE%\\Documents\\MyFirstProject"

You can use the following command to display your current directory:

cd

The current working directory should now be MyFirstProject.

**5\. Creating a README File**

A README file provides information about a project. It usually describes the project's purpose, contents, setup requirements, and usage instructions.

**Step 1:** Open Notepad from Command Prompt:

notepad README.md

If prompted to create a new file, select Yes.

**Step 2:** Add the following example content:

\# My First GitHub Repository

Welcome to my first GitHub repository!

\## About This Project

This repository contains my initial practice

project for learning Git and GitHub.

\## Objectives

\- Understand Git basics.

\- Learn repository management.

\- Practise committing changes.

\- Publish project files on GitHub.

\## Author

Your Name

**Step 3:** Save the file as README.md in the MyFirstProject directory.

**Step 4:** Close Notepad.

The local project folder now contains a README file that can be added to Git.

**6\. Configuring Git**

Before creating commits, configure your Git username and email address.

Git uses this information to identify the author of each commit.

**Step 1:** Set your Git username:

git config --global user.name "Your Name"

Replace Your Name with the name you want associated with your commits.

**Step 2:** Set your Git email address:

git config --global user.email "<your-verified-email@example.com>"

Use an email address associated with your GitHub account. You can also use your GitHub-provided noreply email address to help protect your personal email address.

**Step 3:** Verify the configuration:

git config --global --list

Check that the username and email address are displayed correctly.

**Note:** The --global option applies these settings to all Git repositories for your Windows user account. These settings identify commit authorship; they do not authenticate you to GitHub.

**7\. Initialising a Git Repository**

Once the local project folder is ready, initialise it as a Git repository.

**Step 1:** Make sure Command Prompt is open in the MyFirstProject directory.

**Step 2:** Execute:

git init -b main

This command initialises a new Git repository and creates the initial branch named main.

**Step 3:** Verify the repository status:

git status

Git should report that the repository is on branch main and that README.md is an untracked file.

An untracked file is a file that exists in the project directory but has not yet been added to Git's tracking area.

**8\. Adding and Committing Project Files**

Git uses commits to record changes made to project files.

**Step 1:** Add the README file to the staging area:

git add README.md

The staging area contains files selected for inclusion in the next commit.

**Step 2:** Check the repository status:

git status

The README file should now appear under changes to be committed.

**Step 3:** Create your first commit:

git commit -m "Initial commit"

The commit records the staged changes in the local repository.

**Step 4:** Verify the commit:

git log --oneline

Git displays the commit history, including the initial commit.

**9\. Creating a Repository on GitHub**

After preparing the local repository, create an empty remote repository on GitHub.

**Step 1:** Open the GitHub website:

<https://github.com/>

**Step 2:** Sign in to your GitHub account.

**Step 3:** Click the plus (+) icon in the upper-right corner of the page.

**Step 4:** Select **New repository**.

**Step 5:** Enter the repository details:

- **Repository name:** MyFirstProject
- **Description:** My first project for learning Git and GitHub.
- **Visibility:** Select Public or Private.

A public repository can be viewed by anyone. A private repository is restricted to authorised users.

**Step 6:** Leave the options for adding a README file, .gitignore, and license unchecked.

This tutorial already created and committed a local README file. Creating another initial commit on GitHub may cause a history conflict when connecting the two repositories.

**Step 7:** Click **Create repository**.

GitHub creates the remote repository and displays its Quick Setup page.

**10\. Connecting the Local Repository to GitHub**

The next step is to connect the local Git repository to the newly created GitHub repository.

**Step 1:** Locate the HTTPS repository URL on the GitHub Quick Setup page.

It should follow this format:

<https://github.com/YOUR-USERNAME/MyFirstProject.git>

Replace YOUR-USERNAME with your actual GitHub username.

**Step 2:** Return to Command Prompt.

Make sure you are still working inside the MyFirstProject directory.

**Step 3:** Add the GitHub repository as the remote destination:

git remote add origin <https://github.com/YOUR-USERNAME/MyFirstProject.git>

Replace the example URL with your actual repository URL.

The name origin is the conventional name used for the primary remote repository.

**Step 4:** Verify the remote connection:

git remote -v

Expected output format:

origin <https://github.com/YOUR-USERNAME/MyFirstProject.git> (fetch)

origin <https://github.com/YOUR-USERNAME/MyFirstProject.git> (push)

This confirms that Git has registered the remote repository.

**11\. Publishing Your Project to GitHub**

Once the local repository is connected to GitHub, upload the committed files.

**Step 1:** Execute:

git push -u origin main

This command pushes the local main branch to the remote repository.

The -u option establishes an upstream relationship between the local branch and the remote branch. This makes future push and pull operations easier.

**Step 2:** Complete authentication if prompted.

With Git Credential Manager, a browser window may open and ask you to sign in to GitHub and authorise access.

Follow the authentication instructions to complete the process.

**Step 3:** Wait for Git to finish uploading the files.

**Step 4:** Open your GitHub repository in a browser and refresh the page.

You should now see the uploaded README.md file and its contents.

Congratulations! You have successfully created and published your first GitHub repository.

**12\. Updating Your GitHub Repository**

After publishing a project, you may need to update files or add new content.

Follow these steps whenever you want to publish changes.

**Step 1:** Modify an existing file or create a new project file.

For example, open the README file:

notepad README.md

Make the necessary changes and save the file.

**Step 2:** Add the modified file to the staging area:

git add README.md

To stage all changes in the current project directory, you can use:

git add .

Review the changes before staging everything.

**Step 3:** Create a new commit:

git commit -m "Update project documentation"

**Step 4:** Push the changes to GitHub:

git push

**Step 5:** Refresh the GitHub repository page to confirm that the updated files are visible.

**13\. Common Issues and Troubleshooting**

The following table describes common issues users may encounter while working with Git and GitHub.

| **Problem**                         | **Possible Cause**                                                                                  | **Recommended Solution**                                                                                       |
| ----------------------------------- | --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| 'git' is not recognized             | Git is not installed or accessible through PATH.                                                    | Install Git for Windows and reopen Command Prompt.                                                             |
| Author identity unknown             | Git username and email are not configured.                                                          | Configure user.name and user.email using git config.                                                           |
| Remote origin already exists        | A remote named origin is already configured.                                                        | Check it using git remote -v. Use git remote set-url origin YOUR-REPOSITORY-URL if the URL needs changing.     |
| Authentication failed               | GitHub authentication is unsuccessful or credentials are outdated.                                  | Complete browser authentication through Git Credential Manager or configure a supported authentication method. |
| src refspec main does not match any | The local branch does not contain a commit named for the branch being pushed.                       | Create an initial commit and verify the branch using git branch.                                               |
| Push rejected                       | The remote repository already contains commits that are missing locally, or the branch has changed. | Review the Git error and reconcile the local and remote histories before pushing again.                        |

**Important:** GitHub does not accept an ordinary account password for Git operations over HTTPS. Use Git Credential Manager or a supported personal access token instead.

**14\. Best Practices for Managing GitHub Repositories**

Follow these recommendations to keep your repositories organised and professional.

- Write a clear README file explaining the project and its purpose.
- Use meaningful repository names and descriptions.
- Create descriptive commit messages.
- Keep project files organised into appropriate folders.
- Add a .gitignore file to exclude unnecessary files.
- Never upload passwords, API keys, access tokens, or other confidential information.
- Review repository visibility before publishing.
- Update documentation whenever important project changes are made.

For portfolio projects, public repositories make it easier for recruiters and other professionals to review your work. However, check all files for confidential information before making a repository public.

**15\. Conclusion**

GitHub provides an effective way to store, manage, and share software development projects.

By following this tutorial, users have learned how to create a local project, initialise a Git repository, stage and commit files, establish a remote connection, and publish their work on GitHub.

Understanding these fundamental Git commands provides a foundation for version control, collaborative development, and maintaining a professional software development portfolio.

**16\. References**

1. Git. <https://git-scm.com/install/windows>
2. GitHub Docs. <https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository>
3. GitHub Docs. <https://docs.github.com/en/get-started/git-basics/managing-remote-repositories>
4. GitHub Docs. <https://docs.github.com/en/get-started/git-basics/setting-your-username-in-git>
5. GitHub Docs. <https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address>
6. GitHub Docs. <https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git>
