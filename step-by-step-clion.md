<!---
name: Step by step with CLion plugin
route: /docs/cpp/usage/step-by-step
parent: Documentation
menu: Usage
description: step by step guide how generate tests with UTBotCpp   
--->

Step by step guide on how to get started with CLion plugin for UTBot. 

This guide assumes you have already installed and ran server, and also you have installed CLion plugin. 

1) #### Install CLion plugin
   [installation guide](install-clion-plugin)

2) #### Open project in CLion
   For test project, we recommend to
   use [c-example](https://github.com/UnitTestBot/UTBotCpp/tree/main/integration-tests/c-example)
3) #### `(remote only)` Configure CLion SFTP deployment
- Open `Settings -> Build, Execution, Deployment -> Deployment`
- Create SFTP configuration: click `+` and choose or create SSH config with server host and port, than
specify the path to your project on the remote machine in mappings: for that click `auto-detect`
button to determine `Root path` and then go to `Mappings` and fill in path **relative to 
Root path** to project on remote host. 
- Go to `Options` and turn on upload on change

Here is demo of these three steps:
![sftpConfigDemo](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/sftp/sftp-config.gif?raw=true)

- Go to `Project view` and right-click on your project root, then
  choose `Deployment`, click `Upload to ...` and choose the name of your
  SFTP configuration:

![sftpUploadDemo](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/sftp/upload.gif?raw=true)

4) #### Configure CLion plugin
   - Press `Shift` twice and search for `UTBot: Quickstart Wizard` or click on a connection widget 
and choose `Quickstart Wizard`: 

<img src="https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/wizard/invoke-from-statusbar.png?raw=true" alt="invokeWizardFromStatusBar" width="300">

   - `Host` on `Connection` step
      - `(same machine)` set `localhost`
      - `(remote only)` set same with SFTP host ip
   - `Port` on `Connection` page by default `2121`, or `$PORT` that you use then run `./utbot_server_restart.sh $PORT`
   - `Remote Path` on `Connection` step
       - `(same machine)` set path to empty 
       - `(remote only)` set same with SFTP mapping
   - use default `Build Directory` and `CMake Options`

![](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/wizard/wizard-demo.gif?raw=true)

5) #### Check project configuration 
   - Click on the connection widget and choose `Configure project`
   - Click on the `Generate build directory`
   - Click on the `Generate Missing Json Files`

   ![](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/configure-project.gif?raw=true)

6) #### Generate tests
    [More generate tests](generating-tests-clion)
    - For project
        - in CLion invoke `UTBot: Generate Tests For Project` action from the search (opened by pressing `Shift` twice)
        - right click on any item in CLion project view and choose `UTBot: Generate Tests For Project`
    - For file 
        - for opened c/cpp file in editor: right click in editor, choose `UTBot generate tests...` and then `For Current File`
        - or invoke `UTBot: Generate Tests For File` action from the search (opened by pressing `Shift` twice)
        - or right click on c/cpp file in project view and choose `UTBot: Generate Tests For File`
    - For function open file with function
        - place cursor in function body, right click `UTBot generate tests...`, choose invoke `UTBot: Generate Tests For Current Function`
        - place cursor in function body, invoke `UTBot: Generate Tests for Current Function` from search (opened by pressing `Shift` twice)
