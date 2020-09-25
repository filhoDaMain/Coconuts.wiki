# Configuring an IDE for Coconuts development
**If you want to tweak with Coconuts source code or contribute to its development**, then it's advisable to configure a workspace in your IDE containing both the Coconuts and a Demo project that links with Coconuts generated libraries.
<br/><br/>
In this page we will use Apache Netbeans IDE as an example on how to
1. [Configure the IDE workspace](#1-Configure-the-IDE-workspace);
2. [Configure Coconuts project properties](#2-Configure-Coconuts-project-properties) to build the libraries;
3. [Configure the Demo project properties](#3-Configure-Demo-project-properties) to build, link with Coconuts libraries and run the game.
4. [Build Coconuts and the Demo project](#4-Build-Coconuts-and-the-Demo-project)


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


## 2. Configure Coconuts project properties
* Right click on the Coconuts project and select **Properties**
<p align="center">
  <img src="https://user-images.githubusercontent.com/44137701/94250817-9f4b5100-ff19-11ea-9daf-4c10b01fbfea.png"/>
</p>

* Navigate on the left panel to Build > **Pre-Build** category and edit the following properties:

  | Property  |  Choose  |
  | ------------------- | ------------------- |
  |  **Working Directory** |  path to Coconuts/**build** |
  |  **Command Line** |  absolute_path_to_/**cmake ..** |
  |  **Pre-build First** |  **enable** to run cmake before make as default |

  **NOTE:** Don't forget the " **..** " after the cmake path on **Command Line** property! This is the relative path to the top-level CMakeLists.txt relative to the build directory you've chosen.
<p align="center">
  <img src="https://user-images.githubusercontent.com/44137701/94253958-f6ebbb80-ff1d-11ea-80a1-340118f5ca6f.png"/>
</p>

* On Build > **Make** category edit the following properties:

  | Property  |  Choose  |
  | ------------------- | ------------------- |
  |  **Working Directory** |  path to Coconuts/**build** |
  |  **Build Command** |  **make -j** |
  |  **Clean Command** |  **make clean** |

<p align="center">
  <img src="https://user-images.githubusercontent.com/44137701/94254910-55fe0000-ff1f-11ea-9ce0-92ba548e3b43.png"/>
</p>

* On Code Assistance > **C++ Compiler** category edit the following properties:

  | Property  |  Choose  |
  | ------------------- | ------------------- |
  |  **Include Directories** |  Choose the include directories of Coconuts and all the 3rd party vendor include directories |
  |  **Preprocessor Definitions** |  Type **GLFW_INCLUDE_NONE** |
  |  **C++ Standard** |  Choose **version 11** |

<p align="center">
  <img src="https://user-images.githubusercontent.com/44137701/94256072-1e905300-ff21-11ea-9e40-cdf20b56e2f9.png"/>
</p>

## 3. Configure Demo project properties
* Right click on the Demo project and select **Properties**

* On Build > **Pre-Build** category edit the following properties:

  | Property  |  Choose  |
  | ------------------- | ------------------- |
  |  **Working Directory** |  path to Demo/**build** |
  |  **Command Line** |  absolute_path_to_/**cmake ..** |
  |  **Pre-build First** |  **enable** to run cmake before make as default |

  **NOTE:** Don't forget the " **..** " after the cmake path on **Command Line** property! This is the relative path to the top-level CMakeLists.txt relative to the build directory you've chosen.

* On Build > **Make** category edit the following properties:

  | Property  |  Choose  |
  | ------------------- | ------------------- |
  |  **Working Directory** |  path to Demo/**build** |
  |  **Build Command** |  **make** |
  |  **Clean Command** |  **make clean** |

* On **Run** category edit the following properties:

  | Property  |  Choose  |
  | ------------------- | ------------------- |
  |  **Run Command** |  **./demo** (demo is the name of the output binary as you've choosen with the CMake macro **add_executable()** ) |
  |  **Build Command** |  path to Demo/**bin** |

<p align="center">
  <img src="https://user-images.githubusercontent.com/44137701/94257162-c78b7d80-ff22-11ea-9a0a-634336242387.png"/>
</p>

* On Code Assistance > **C++ Compiler** category edit the following properties:

  | Property  |  Choose  |
  | ------------------- | ------------------- |
  |  **Include Directories** |  Choose the include dirs of Coconuts and all the 3rd party vendor include dirs provided by Coconuts |

<p align="center">
  <img src="https://user-images.githubusercontent.com/44137701/94257472-42549880-ff23-11ea-93a3-fe0454376165.png"/>
</p>

## 4. Build Coconuts and the Demo project

After configuring the Coconuts and the Demo project properties you should now be able to use the GUI interface of your IDE to Build, Clean-Build and Run.

**NOTE:** Always Build the Coconuts before Demo project if changes have been made to Coconuts

**NOTE:** Run is only available for the Demo project, since the output of Coconuts are its libraries.

<p align="center">
  <img src="https://user-images.githubusercontent.com/44137701/94259343-3a4a2800-ff26-11ea-979e-353a6d5d9335.png"/>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/44137701/94259442-5ea60480-ff26-11ea-8176-d9864f8bc515.png"/>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/44137701/94259503-767d8880-ff26-11ea-964b-a6c7f41d4954.png"/>
</p>