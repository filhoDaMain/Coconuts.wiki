# Configuring an IDE for Coconuts development
**If you want to tweak with Coconuts source code or contribute to its development**, then it's advisable to configure a workspace in your IDE containing both the Coconuts and a Demo project that links with Coconuts generated libraries.
<br/><br/>
In this page we will use Apache Netbeans IDE as an example on how to
1. [Configure the IDE workspace](#1-Configure-the-IDE-workspace);
2. Configure Coconuts project properties to build the libraries;
3. Configure the Demo project properties to build, link with Coconuts libraries and run the game.

## 1. Configure the IDE workspace
Because Coconuts is just a collection of static libraries we can't debug it without an application source code. We will use the provided Demo project as an example of a Coconuts application that links with Coconuts' libraries in order to produce an executable program that can be debugged.
<br/><br/>
Hence, we recommend to create a workspace containing both the Coconuts project and the Demo project.
<br/><br/><br/><br/>
**NOTE: Regarding Apache Netbeans IDE in particular**
- before creating the workspace we first need to create a Netbeans project for each sub-project contained in the workspace
- we then create a workspace and import both previously created Netbeans projects
<br/><br/><br/><br/>
### 1.1 - Create Netbeans projects
#### Coconuts
* Select **File > New Project**
* On the window that appears choose the option **C/C++ Project with Existing Sources**
* **Next**
<p align="center">
  <img src="https://user-images.githubusercontent.com/44137701/93016577-3a5b3700-f5ba-11ea-85d8-5dd8b10eb79e.png"/>
  <img src="https://user-images.githubusercontent.com/44137701/93016603-6a0a3f00-f5ba-11ea-9afd-a0eb32e8c26e.png"/>
</p>

* Browse and select the the directory containing the Coconuts source code (.../Coconuts/**Coconuts**)
* On **Select Configuration Mode** choose **Custom**
<p align="center">
  <img src="https://user-images.githubusercontent.com/44137701/93016694-0cc2bd80-f5bb-11ea-9413-7503f3fce486.png"/>
</p>

* Click **Next** until step 7 (we will manually configure the project properties later)
* On step 7 select **Finish** (the default location for the Netbeans project folder should be Ok)
<p align="center">
  <img src="https://user-images.githubusercontent.com/44137701/93016879-41834480-f5bc-11ea-88f8-adb106c3fa3b.png"/>
</p>

* You should now be able to se on the Files tab the project loaded with a **nbproject folder** (this is where Netbeans stores its metadata and **should not be uploaded to the repository**)
<p align="center">
  <img src="https://user-images.githubusercontent.com/44137701/93016950-d4bc7a00-f5bc-11ea-8b43-f0fbe09d4935.png"/>
</p>

#### Demo application / game
* Follow all the same previous steps to create a Netbeans project for the Demo application.
* On step 2 choose the location of the Demo project instead
<p align="center">
  <img src="https://user-images.githubusercontent.com/44137701/93017065-befb8480-f5bd-11ea-81bb-b17a64a136e3.png"/>
</p>

### 1.2 - Create Netbeans project group (workspace)
* Select File > **Project Groups**
* On the window that appears choose **New Group**
* Give a name to the group (we choose Coconuts)
* For the group type, choose **Folder of Projects** and browse and select the **directory where you have cloned this repository** (the one containing both Netbeans projects created before)
<p align="center">
  <img src="https://user-images.githubusercontent.com/44137701/93017283-44cbff80-f5bf-11ea-8a3e-74afbd623ffb.png"/>
  <img src="https://user-images.githubusercontent.com/44137701/93017295-57decf80-f5bf-11ea-8fb0-0cedcbfbe780.png"/>
</p>

**NOTE:**

**If you want to tweak with the Coconuts source code, then it is advisable to import the Coconuts itself and the Application** (your game source code) **as two separate projects into your IDE workspace**.
<br/><br/><br/><br/>
We will use the the provided Demo source code as an example of a game application and import it alongside with the Coconuts source code.

We will be using the Apache Netbeans IDE as an example.
<br/><br/>
# Creating Netbeans projects
Starting with a fresh Netbeans installation we will:
1) [Create a Coconuts library Netbeans project](#1-Coconuts-library-Project);
2) [Create a Coconuts application Netbeans project based on the provided Demo source code](#2-Demo-application-project);
3) [Group the Coconuts library and the application in a single workspace to ease of access to both source codes](#3-Workspace-configuration);
4) i)  [Configure Netbeans IDE to build Coconuts](#41-Build-Coconuts-library)

   II) [Configure Netbeans IDE to build an executable Demo application linked with Coconuts](#42-Build-Application-executable)


## 1. Coconuts library project
Select Project > **New Project** 

![01](https://user-images.githubusercontent.com/44137701/92995528-5d271600-f4fc-11ea-94ad-3e1a2b315d84.png)

On the window that appears select **C/C++ project** and choose the option **Project with Existing Sources**
![02](https://user-images.githubusercontent.com/44137701/92997575-38d33580-f50c-11ea-9a70-defaa7d20cc6.png)


## 2. Demo application project

## 3. Workspace configuration

## 4. Netbeans IDE configuration
### 4.1 Build Coconuts library
### 4.2 Build Application executable