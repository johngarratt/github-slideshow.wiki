> > ## Prepare to set sail!

We're thrilled to have you embark on this exciting journey of exploration and discovery.

Before we hoist the sails, it is crucial to first get your sea legs and acquire the proper vessel. In this first section, we'll guide you through setting up your development environment — your very own ship in these waters. 

Next, you'll take the helm and ship your first pull request in a sandbox environment. A sandbox is a controlled environment for learning! So you can focus on the program without worrying about _breaking_ Shopify's source code. The sandbox will be your maiden voyage, testing the waters and getting a feel for the currents and winds of our tech ecosystem.

Prepare yourself for a journey of challenges, learning and untold rewards for those prepared to brave the unknown!

<p align="center">
  <img src="https://github.com/Shopify/zero-to-code-summit/blob/857323492fc5ad95c23e606fd03f339a830ce131/images/set_sail_boat.jpeg" alt="Boat being built" width="300" >
</p>
<details>
<summary><strong>Module 1: Build your boat - Setting up your Developer tools at Shopify</strong></summary>
<br>
<details><summary><strong>Step 1: Set up you Shopify GitHub account</strong></summary>

> 💭 What if I don’t write code in my day to day work?<br>
> Everyone at Shopify should have a GitHub account, not just people writing code! A GitHub account lets you participate in important discussions about how our products are changing on a day-to-day basis.

**Instructions**

  1. Follow the directions on the [Get access to GitHub](https://vault.shopify.io/page/Get-access-to-GitHub~dhba053.md)

> 🤔 If you don't have GitHub access, how can you be reading this?

</details>

<details>
<summary><strong>Step 2: Set up VS Code</strong></summary>
<br>

**Visual Studio Code (VS Code for short)** is Shopify's code editor of choice. 

> 💭 What is a code editor?<br>
>> Great question! Code editors are text editor programs designed specifically for editing source code of computer programs.

**Instructions**
1. Open the **Self Service app**.
2. Search for `Visual Studio Code`.
3. Install the editor as an app on your computer.
<table align="center">
  <tr>
    <td>
      <img src="https://github.com/Shopify/zero-to-code-summit/blob/db0be7c7e6a4f636467d765b047c173b4574aa8a/images/self_service.png" alt="Image of self service" width="500">
      <br>
      <em>The Self Service app that comes installed on your Shopify Macbook.</em>
    </td>
  </tr>
</table>
</details>

<details>
<summary><strong>Step 3: Set up Spin</strong></summary>
<br>

**Spin** is an internal Shopify tool that creates disposable virtual development environments using Google Cloud Platform. Spin allows you to edit code and view your changes before deploying your changes to production.

> 💭 Why Spin?
> As Shopify has scaled, some of our software projects have become very large, and can cause laptop performance to suffer when projects are run locally using our legacy dev tools.
>
> The goal of Spin is to make development environments faster and more reliable, offload resource usage from developers' laptops, and make it easier to view and test changes.

**Instructions**

| Section | Details | Image |
|------|---------|---------|
| **1. WARP** | - Spin uses WARP to establish a VPN (Virtual Private Network) connection from your device to the Spin infrastructure. <br><br> **a. Check for WARP:** <br> - Most likely, WARP is already installed on your Mac from IT onboarding at Shopify. <br>- Search for the WARP logo on the right side of your desktop menu (see image to right). <br><br> **b. Update WARP:** <br>- If the WARP logo is present, check for updates and ensure to install any outstanding updates. <br><br> **c. Install WARP:** <br>- If you don’t have WARP installed, open the Self Service app and search for "Cloudflare WARP Client" to install it. |   <img src="https://github.com/Shopify/zero-to-code-summit/blob/cb109a6c2d784137101a74b9a767538e025e0271/images/01_warp.jpg" alt="WARP on Desktop" width="300" > |
|**2. Spin Client**| The spin client allows you to create and manage Spin instances from a terminal window. <br><br>**i. Download and Open Spin Installer:**<br>- Download the Spin Installer following [this link](https://spin.up.dev/spin-install.rb). It will be automatically saved in your Downloads folder. <br>- Find the file spin-install.rb in your downloads and right click on the file and open it with VS Code. <br><br>**ii. Install spin using terminal in VS Code:**<br>- Your MacOS has a terminal command line, but for this week’s hacking, we will use your code editor, VS Code. <br>- Create a new terminal in VS Code by selecting from the top menu bar `Terminal > New Terminal` or use the shortcut `Ctrl` + `` ` ``<br> -The terminal will launch at the bottom of the window. Paste this code `ruby ~/Downloads/spin-install.rb` into the terminal and press enter.<br> - Enter your computer password when prompted.<br>- In your terminal enter `spin login` to finalize the installation.   |<img src="https://github.com/Shopify/zero-to-code-summit/blob/592cb5945871e4651d3be7b929df2492c6077a97/images/01_spin_vscode.png" alt="Open spin-install with VS Code" width="400" ><br>_Open spin-install with VS Code_ <br><br><img src="https://github.com/Shopify/zero-to-code-summit/blob/7277142b82d83ee3030e2cac11ea9efc75cead10/images/01_terminal_spin_code.png" alt="Add code to terminal" width="400" ><br>_Paste code to install spin in your terminal_|
|All aboard!|🎉 Congratulations, your boat is built 🚢. Let's set sail|<img src="https://github.com/Shopify/zero-to-code-summit/blob/5c91c8229276ec4d3bee3e413d4159ff8a974857/images/01_setting_sail.jpeg" alt="Boat setting sail" width="400" >|

> 💭 What is a terminal window? <br>
> Glad you asked, here’s what [Shopify’s ChatGPT](http://chat.shopify.io/) has to say: A terminal window, also known as a command line interface or shell, is a text-based interface used to interact with a computer system through typed commands. It allows users to execute commands to perform various tasks such as navigating the file system, running programs, managing files, and more.

</details>
</details>

<details>
<summary><strong>Module 2: Set sail - Shipping your first Pull Request (PR)</strong></summary>

When you learn any new craft, whether it is sailing or writing code, there are specific terms and language associated with that craft. Before we set sail, let's dig into a few of those terms.<br>

>Terminology
> * `repo:` or repository is a folder where the code for applications is stored. At Shopify our repos are stored in GitHub.
> * `git:` Is a version control system used to manage repositories, allowing multiple developers to collaborate on a project, track changes, and maintain different versions of the codebase.   
> * `branch:` Developers create branches in a repo to work on updates, new features, or fixes without affecting the stable version of the project in the main branch. 
> * `main:` This branch serves as the "source of truth" for an application. It contains the most stable and tested version of the codebase, and is typically what is deployed to production environments for end users to access. Older repos used the term `master` but this has largely been replaced.
> * `PR:` pull requests share the work devs do on a branch and provide a way for developers to collaborate, review code, discuss changes, and ensure that the changes function as expected before they are merged into the main codebase.
> * `merge:` when a PR is approved, it is merged into the main branch and the changes are deployed to production.
> * `deploy:` the process of moving code to production where it is visible to all users.

The image below provides a visualization of the developer workflow:
1. An `issue` is identified (this could be a bug or a feature to be created)
2. A `branch` is created off the main branch and this is where the changes are made.
3. As changes are made, the developer pushes their changes to their branch and this is called a `commit`. 
4. When done, the developer creates a `pull request` or PR.
5. With the PR open, other devs will do a `code review` and test and analyze the changes proposed. As part of the code review, comments and additional changes might be made.
6. After the PR is approved, the code is `merged` into the main branch. 
<p align="center">
<a href="https://github.com/Shopify/zero-to-code-summit/blob/a7e5aed9b914d8170fa4994502ca65757b14acbb/images/00_02_developer_workflow.png" target="_blank"><img src="https://github.com/Shopify/zero-to-code-summit/blob/a7e5aed9b914d8170fa4994502ca65757b14acbb/images/00_02_developer_workflow.png" width="500" /></a><br>
</p>
You can always come back to this introduction to refresh the terminology. Let's now get into our first activity!
<details>

<summary><strong>Shipping your first PR at Shopify Instructions :writing_hand: </strong></summary>

<br>
In this exercise, you'll find a typo on a webpage and run through each step of Shopify's shipping workflow to fix it. Estimated time: 1.5 hours.

<br> Here’s an overview of each step in Shopify’s shipping workflow:

<a href="[https://github.com/Shopify/zero-to-code-summit/blob/565cebc9fa07e25689f59df092e0ec68a0a5501d/images/branch_image.png" target="_blank](https://github.com/Shopify/zero-to-code-summit/blob/de24e78575bab3789018e5f01a770f30e320cf54/images/shipping_workflow.png)"><img src="https://github.com/Shopify/zero-to-code-summit/blob/de24e78575bab3789018e5f01a770f30e320cf54/images/shipping_workflow.png" width="2000px" /></a><br>

<details>

<summary><strong>Part 1: Scope the problem space</strong></summary>

- Open a browser and navigate to [https://shipping-to-production.shopify.io/DefaultSandbox](https://shipping-to-production.shopify.io/DefaultSandbox)
- Look for the two errors on the webpage. 
- Hints: 
  - One is a textual error and the other is a visual error.
  - Click on [Finished Product](https://shipping-to-production.shopifycloud.com/FinishedProduct) to see what the webpage is supposed to look like.

</details>

<details>

<summary><strong>Part 2: Create a Spin Workspace and branch in order to create a safe environment to fix the typo</strong></summary>

<br> We are now going to create a cloud-based _copy_ of the learning repository shipping-to-production in order to run your app and your code. 

| 1. Create a spin instance |
|:------|
| Open VS Code and open a new terminal (`Ctrl` + `` ` ``). Create a Spin instance of the project repo by typing the following command: `spin up shipping-to-production` | 

| 2. Open the codebase |
|:------|
|In the same terminal open the codebase for the shipping-to-production repo by typing `spin code`|


| 3. Open your test version of the app in your browser |
|:------|
|On the lefthand menu bar of VS Code, click the Shopify bag. Just to the right of the Shopify bag you will see a dropdown called `URLS`. Select the 🔗 Shipping to Production to open the test app in your browser. Any changes you make will display here |

| 4. Make a branch   |
|:------|
|In the VS Code window that has the shipping-to-production codebase, create a new terminal by pressing `Ctrl`+`` ` ``. <br> <br> - This will be a spin terminal and you will know you are in the right spot if you see this symbol ꩜ in your terminal<br> - Make a branch to work off of by typing `git checkout -b branchName` where branchName is your own name.<br> <br>**Note:** Normally, you’d name your branch something that communicates what you’re doing, like “fixing Spotify typo,” but since we’re all working on that, use the following naming convention name_first_PR to help avoid conflicts.<br> <br><a href="https://github.com/Shopify/zero-to-code-summit/blob/55d68ce2f49257ee50a9ca8cc9df214f3062d777/images/spin_open.png" target="_blank"><img src="https://github.com/Shopify/zero-to-code-summit/blob/55d68ce2f49257ee50a9ca8cc9df214f3062d777/images/spin_open.png" width="2000px" /></a><br>Click to see larger version<br>|


| 5. Create a new sandbox   |
|:------|
|In the same terminal tab where you created your git branch (terminal tab 1), type `dev create-sandbox YourName` and replace `YourName` with your own name.<br> <br>If your sandbox was successfully created, you should see a message in the terminal that says, “Your sandbox has been created and committed, YourName! 👾”<br> <br><a href="https://github.com/Shopify/zero-to-code-summit/blob/78eb57ad8ad98b8c141c22b02202abb6feea6347/images/sandbox_created.png" target="_blank"><img src="https://github.com/Shopify/zero-to-code-summit/blob/78eb57ad8ad98b8c141c22b02202abb6feea6347/images/sandbox_created.png" width="2000px" /></a><br>Click to see larger version<br>| 

</details>

<details>
<br>
<summary><strong>Part 3: Build, Tophat, PR and Review</strong></summary>
<br> 
🔍 <strong>What’s Happening?</strong><br>
<br>In part 2 you created a sandbox within your branch to safely make any of your edits. In this step you are editing the code that is hosted and running in your Spin instance (the cloud base copy of the repo). Build is the fun part where you get to actually fix the error in the website. Wait, and what is Tophat? “Tophatting” is a Shopify term which means checking your own code locally before opening the PR.

Hint: Ask [chat.shopify.io](http://chat.shopify.io/) what running locally means 😉<br>

| 1. Search for the textual error |
|:------|
|In VS Code, use the search feature to find the word textual error you found on the website in part 1. Note that several files will be found.<br> <br>- Find the file that is in your sandbox (with your name, as created earlier)<br>- Open the file<br><br><a href="https://github.com/Shopify/zero-to-code-summit/blob/6fa0889660b33a8a0629e56676d3418b93f4f2db/images/VS_search_feature.png" target="_blank"><img src="https://github.com/Shopify/zero-to-code-summit/blob/6fa0889660b33a8a0629e56676d3418b93f4f2db/images/VS_search_feature.png" width="2000px" /></a><br>Click to see larger version<br>|

| 2. Make your edits |
|:------|
|Ensure you are working within the sandbox you created. :warning: **Do not change the content under DefaultSandbox.**<br> <br>- At a minimum, fix the textual error.<br> - If you like, you can also add an image, as you’ll notice there’s a missing image on the page if you compare it with the finished product. That [image can be found here](https://burst.shopifycdn.com/photos/smiling-cafe-owner.jpg?width=1850). You can also have fun with it and find another image online to replace it with, and/or add some more text to the page.<br> <br>Save your changes when you’re done and ready to Tophat 🎉|

| 3. Tophat your changes |
|:------|
|You can see your changes by [refreshing your open browser tab ](https://shipping-to-production.shopify.io/) (navigate to **Sandboxes > “YourName”)** <br> <br>Check and make sure everything looks as expected.<br><br>To fix any issues, run this in your spin terminal: `yarn sewing-kit format `<br><br>You just tophatted your work! 🎉|

| 4. Commit your changes |
|:------|
| 🔎 What's happening? Currently you have saved your file, but you haven’t changed your local version of the repository. We will use Git in our spin terminal to make this change.<br> <br> - Add the file that you changed to the “staging area” where it can later be committed by typing  `git add .` *This tells Git that you want to include this file as part of your update.* <br>-Commit your changes:`git commit -m “your meaningful commit message here”` *This will create a historical snapshot of your repository at this point. Your commit message should describe the change you made.*|

| 5. Write a PR |
|:------|
|At Shopify, we consider PRs and commits to be historical data. Even if your team has context on what and why you’re doing something, a developer in 5 years will not. Before you can open a pull request, you need to push your branch and changes from your spin workspace to the remote repository.<br><br>- Transfer your changes to the remote repository by typing:  `git push -u origin branchName` <br>- Open a pull request by clicking on the link that appears after the `Create a pull request…`  output from the previous command. This will open a template to complete. <br><a href="https://github.com/Shopify/zero-to-code-summit/blob/4e9e23c0ab4c685d91bb5bab2ec31e674d795c4e/images/pr_request_template.png" target="_blank"><img src="https://github.com/Shopify/zero-to-code-summit/blob/4e9e23c0ab4c685d91bb5bab2ec31e674d795c4e/images/pr_request_template.png" width="400px" /></a><br>
**Pro tips to completing the template:** <br> 
✅ Consider it part of your job to use your PR to make your reviewer’s job easy!<br> 
✅ Each PR should have only a single responsibility.<br> 
✅ Write a title for the PR that has your name and a brief description.<br> 
✅ The template is written in.<br> 
✅ There is also an editor that will help with formatting.<br> 
✅ Under “What”, it’s best practice if you made visible changes to include a screen capture of the changes you made.<br> 
✅ Make sure you’ve put an ‘X’ in the two boxes:<br>[✖️]I have 🎩'd this locally<br>[✖️] I have requested reviews or pinged the relevant persons/teams.|

| 7. Code Review |
|:------|
| 🔎 <strong>What's happening?</strong> Code reviews are critical to shipping good quality code. At Shopify, usually approval from 1 to 2 people is sufficient. Code reviewers should feel as responsible for the PR as the person writing the code. <br> <br> - Add 1 peer that you have been working with as reviewers.<br> - Share with that person the link to your Spin instance so they can see the instance running live.<br> - Run `spin show -o fqdn` in your spin terminal tab to see the full URL. Note: `fqdn` is the actual command, not the four-letter name of a Spin workspace. It stands for 'fully-qualified domain name'.)<br> <br><a href="https://github.com/Shopify/zero-to-code-summit/blob/21cd24bc1308073d70c5bfb21a33569318b0337f/images/adding_reviewers.png" target="_blank"><img src="https://github.com/Shopify/zero-to-code-summit/blob/21cd24bc1308073d70c5bfb21a33569318b0337f/images/adding_reviewers.png" width="2000px" /></a><br>
**What to look for when reviewing your peer's PR?**<br>
✔️ Open the link to the requester's Spin instance
✔️ Tophat their changes: Compare their code and the sandbox in the browser with the [Finished Product.](https://shipping-to-production.shopifycloud.com/FinishedProduct)  
✔️ Be meticulous in your review; focus on what isn’t there.
✔️ Make sure you fully understand what is changing, how, and why. 
✔️ If you don’t understand something, a PR is a good place to ask questions to clarify. One of the goals of code review is to develop a wider shared understanding of the code base. 
✔️ Be as explicit as possible and make it clear whether a comment is a suggestion or a requirement.
✔️ Once you’ve completed your review, say so in the thread along with what the next steps should be (e.g., do you want to review further changes based on your feedback, or can the PR be merged as-is or with some minor tweaks).
</details>

<details>
<summary><strong>Part 4: Ship to Production</strong></summary>
<br>🔍 <strong>What's Happening?</strong><br>
<br>We are in the last step of shipping your first PR to production! 🎉 Once your pull request has been approved, you can start the merge process into the application’s codebase. Shopify utilizes a <a href="https://vault.shopify.io/page/Shopify-Merge-Queue~dhb43d2.md">Merge Queue system</a> where your changes are added to a queue and deployed in order. The steps that are followed include running tests, merging your branch into the main branch and then deploying the main branch into production.<br>

| 1. Ship it! |
|:------|
|To deploy your change to production, in the comment section of your pull request, comment `/shipit`.  _You can also type `/shrimpit` if your heart desires._ You can see deployment status and history in [ShipIt](https://shipit.shopify.io/shopify/shipping-to-production/production). Look for your PR by spotting your name. You can also see the merges queued up and deploying in [Shipit-next](https://shipit-next.shopifycloud.com/Shopify/shipping-to-production), although it’s a bit tougher to see at a glance which one is yours.<br> <br> You will also receive a ping in Slack that your code is deploying. Once the deploy has completed, check out the [production version of the app](https://shipping-to-production.shopify.io/) to see your changes.<br><a href="https://github.com/Shopify/zero-to-code-summit/blob/4da77c3fd0b8f7c293a80329f773a47ad8db40db/images/ship_it.png" target="_blank"><img src="https://github.com/Shopify/zero-to-code-summit/blob/4da77c3fd0b8f7c293a80329f773a47ad8db40db/images/ship_it.png" width="2000px" /></a><br>|
</details>

<details>
<summary><strong>Part 5: Cleanup</strong></summary>
<br>🔍 <strong>What's Happening?</strong><br>
<br>Keeping a clean and organized development space is an important practice. If you no longer need your Spin workspace, like for example because you finished this activity, you should destroy it. Make sure any code changes have been pushed to GitHub (you shipped your PR) first, as they will be lost once the workspace is destroyed.<br><br>Switch to your second terminal tab (where you are running Spin commands):<br>- Run `spin list` to see all of your workspaces.<br> - You can use the workspace name (first column) to destroy it by typing `spin destroy workspaceName`.<br> <br> 

> That’s it! You have now officially shipped your first PR at Shopify. 🎉

</details>

</details>
</details>


<details open><summary>Hello</summary><blockquote>
  <details><summary>```diff
+ World - click me to open```</summary><blockquote>
    :smile:
  </blockquote></details>
  <details open><summary>World</summary><blockquote>
    :smile:
  </blockquote></details>
</blockquote></details>


```diff
+ this will be highlighted in green
- this will be highlighted in red
```