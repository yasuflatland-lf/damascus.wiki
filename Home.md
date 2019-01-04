## What's Damascus?
Damascus is a Liferay Blade tool extension for generating scaffoldings of Service builder portlet with CRUD functionality based on a configuration json file, base.json. 

Also Damascus assist to generate the custom template files specifically for your projects.

## What does Damascus generate?

* CRUD functionality with a model
    * CRUD api / corresponding jsp pages
    * Document & Library access field (if you have a corresponding field in base.json)
    * Assets required field (if you have a corresponding field in base.json)
* Workflow
* Search
* Categories
* Tags
* Trash box
* Comments (Discussion)
* Related assets
* Ratings
* Activities (The activities on the portlet will be recorded and visible on an activity portlet)
* Multiple service builder portlets at once

Damascus just generates the scaffolding codes, so you need to customize them according to your requirements. Please see [codes where you need to implement](https://github.com/yasuflatland-lf/damascus/wiki/3.-Where-requires-custom-implimentations) for more details.

Also, Damascus support custom template generation for your projects.

## Required environment
* Java 1.8 or above
* gradle 3.0 or above need to be installed
* jpm needs to be installed. (instruction to install is as follows)

## How to Install

**Mac**
```bash
curl https://raw.githubusercontent.com/yasuflatland-lf/damascus/master/installers/global | sudo sh
```

**Windows**
1. Download [jpm](https://raw.githubusercontent.com/jpm4j/jpm4j.installers/master/dist/jpm-setup.exe) and install.
2. Install damascus.jar with jpm as follows. ```jpm install https://github.com/yasuflatland-lf/damascus/raw/master/latest/damascus.jar```

## Usage of generating scaffolding files.
Let's make a Todo app with damascus
1. Create a Liferay workspace with Blade cli or Liferay IDE / Liferay Developer Studio. For more details, please see https://dev.liferay.com/develop/tutorials/-/knowledge_base/7-0/blade-cli
2. After creating Liferay workspace, navigate to under ```modules``` folder and run ```damascus -init Todo -p com.liferay.sb.test -v 7.0```
3. Navigate to ```todo``` folder. You'll see ```base.json``` file is created. For detailed configuration, please see https://github.com/yasuflatland-lf/damascus/wiki Just for demonstration now, we'll create a scaffolding as it is.
4. Type ```damascus -create``` and damascus will create a scaffolding service and portlet according to the base.json file.
5. Start up your Liferay server and in the ```todo``` folder, type ```blade deploy```. Blade will run properly and service and portlet will be deployed.
6. Once you create the project, you don't need to use Damascus. When you want to customize services, modify service.xml and *Impl classes and run ```gradle buildService``` as general service builder portlets

## How can I customize ```base.json```?
Please see [here](https://github.com/yasuflatland-lf/damascus/wiki/2.-Customize-base.json-configurations) for the detailed configurations.

## How to update
1. Run ```jpm remove damascus``` to uninstall damascus.
2. Remove all files under ${user}/.damascus folder. If you've modified files, please change them accordingly after regenerating configurations and templates.
3. Follow How to install section to install again

## How can I customize the generated codes?
```TODO``` comments are inserted where you need to customize is required. For more details, please see [here](https://github.com/yasuflatland-lf/damascus/wiki/3.-Where-requires-custom-implimentations)

## How can I compile Damascus on my own?
1. Clone this repository to your local. Please make sure you've already installed Gradle 3.0 or above and jpm.
2. At the root directory, run ```gradle assemble``` then ```damascus.jar``` will be created under ```/build/libs/``` directory.
3. If you've already installed damascus, uninstall it first with ```jpm remove damascus```. Then install it with ```jpm install ./damascus.jar```.

## How can I customize Lexer and Parser of template generation?
Please see more details [here](https://github.com/yasuflatland-lf/damascus/wiki/5.-ANTLR-development-guide)

## IDE settings
Damascus is including lombok library, so you need to configure annotations of lombok to be properly working and compiled on IDEs. Here are how to apply lombok to Eclipse / IntelliJ
##### Eclipse
1. Download lombok https://projectlombok.org/download
2. double click ```lombok.jar``` and select the directory where ```eclipse.exe``` exist
3. Run ```gradle eclipse``` at the project directory and restart IDE, and right click on the project and display context menu, and choose ```gradle > Refresh gradle project```
4. Java files will be displayed properly without errors.
##### IntelliJ
1. ```Preferences - Plugins``` and search Lombok. Install the Lombok plugin.
2. ```Preferences - Build, Execution, Deployment - Compiler - Annotation Processors``` and check ```Enable annotation processing```

## Bug reports / Enhancement requests
In terms of bugs, please post Github issues or send me a PR. In terms of a Enhancement request, please post a issue. Contribution is always welcome!

## What does Damascus stands for?
Damascus is named after "Damascus blade", which is a strong / sharp blade made out from Damascus steel and forged with a lost technology. Liferay has it's official development tool,"Blade", so I gave this name in hope of reinforcement or extension of Blade tool.
