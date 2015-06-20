# Tutorial

## General Informations 
Generally all test resources are located in the project bonita-connector-digitalforms-impl.
The example contains a simple case where attributes on a client can be added before it is pushed to the mobile device. On the mobile device you are able to change the attributes that hasn't been added in the back office (bonita workflow). At the end when you have filled out the form on your mobile device check the field "Form Completed" in the form itself. Once synced back to the form repository, a Bonita REST client will process the synced forms with "Form Completed = true" from the form repository and close the case. 

## Requirements
* iOS 8
* iPad 
* iPhone should run as well
* DigitalForms App (downloadable from your mobile device and not from the browser on your desktop)
* License - Apache V2. (please make modification on the code and try it out)
* Bonita Engine V 6.x and with 7.x it will probable run as well.
* The [Bonita Rest Client](https://github.com/OpenSoftwareSolutions/bonita-restclient) is a separated project.

## Setup
...and here a general guide for you and the steps that you need to take to set it all up. More details follow below with illustration and examples.

1. Use the DigitalForms-1.0.bos file for the workflow definition. 

2. Define your own repository (a ftp account). The repository will also be used as storage for the form instances that are synced back after usage on your mobile device.

3. In the root of your repository place this zip file (contains definition file, translation files etc.)


    digireport-bonita-poc-part3-v0.zip


4. Install the DigitalForms app (download description below)

5. Adjust the parameter in config.digi according to your repository settings.

6. Email your self the config.digi click on it and the app starts with its new configuration of your repository.

7. Change the settings in the DigitalForms connector for your repository according to your repository credentials.

8. Now you are ready to start your Bonita instance with the example.

9. Use the [Bonita Rest Client](https://github.com/OpenSoftwareSolutions/bonita-restclient) to process the form instances that have been used and synced back to the repository. There is a property file that needs your input on the repository and where your Bonita instance is located.

any questions on the tutorial - just contact me (Magnus) on my email: mkarlsson@open-software-solutions.ch

### Illustration of the Integration Landscape
![bonita-overview](images/bonita-overview.png)

## The Form Editor
The form editor for DigitalForms allows you to create your own forms that are executed inside the DigitalForms app on your mobile device. You can design almost any kind of forms and checklists, that run native and offline on yur devices afterwards.
The form editor generates three artifacts, a Definition file, an Instance file and a Multi language file that are used by the DigitalForms app.

The form editor is not public accessible (write us an email if you are interested integrating any other kind of forms) - for this example it is not necessary since we just want to show the integration and not all possibilities with DigitalForms as native mobile form generator.
 
![DigitalForms Form Editor](images/digitalforms-form-editor.png)

### Definition File
The definition file describes behaviors and layout.
 
![Example Definition File](images/example-form-definition-file.png)

### Instance File
The instance file just hold attributes that are transported between mobile devices and 3rd-party systems.
Also added to the workflow instance of BonitaSoft in the example below.
An instance file can be distributed like in our case from a backend or it can be created directly on a mobile device and send back to a backend.

![Example Instance of Form Definition](images/example-form-instance-file.png)

### Multi Language File
The multi language file (can be as many as you like) adds new languages and also manipulates the layout - text etc. can be rendered based on the language used in the form.
 
![Example Multi Language File of a Form Definition](images/example-form-translation-file.png)

## The Form App (DigitalForms)

### Download of the App & Installation
The iOS App it self can be downloaded from this location.

    itms-services://?action=download-manifest&url
    =https://dl.dropboxusercontent.com/s/vvz9l0srpv9qonu/DigitalForms.plist

(Paste the link and open the link from inside your iPhone or iPad and the app will be installed.
You will be asked if you trust the provider during the app installation - just click yes - there are no advertising in the app and no data is collected about you.)

### Config.digi
With the config.digi inside the test resources of the project bonita-connector-digitalforms-impl (src/test/resources/config.digi) you will be able to set the parameters for your repository that you have setup so that DigitalForms can access your files in the repository.

The config.digi has the following content

    <credentials deviceId="E31ABAF9-FEB5-4D88-A9B0-F396568EB794" user="XYXY" password="XXYYY" urlPrefix="ftp" />

the deviceId is the ID that the DigitalForms app will generate once you enter the settings in the app it self. The user is your repository user, password is the password according to your user and the urlPrefix is the subdomain of your repository domain --> (ftp.digireporting.com)

Once you have setup your parameter in the config.digi you can email your self the file and just click on it in your email on the tablet or your cell phone. The app starts with the new configuration based on the form definition in your repository.

### Settings in the App

#### App Icon on your Mobile Device after Installation
![app icon](images/digitalforms-app-icon.png)

#### Settings, available Forms
![available forms](images/settings-available-forms.png)

#### Language Settings
![language settings](images/settings-language.png)

#### App ID (required in the config.digi) 
The id has to be in your config.digi so that you are able to access your form repository

![app id](images/settings-app-id.png)

#### Create new Forms in the App
You will get form instances which you sync to your device and they will be partly filled out.
But you can also create new forms without syncing to your repository.

![create new forms](images/create-new-form.png)

## The Form Definition Repository
The form definition repository is in this example a ftp account that you need to setup.
The credentials created in your repository must be entered in the DigitalForms Bonita Connector otherwise you wan't be able access the form definition and the form instance that is distributed by the Bonita engine.

### Setup of the Form Definition Repository
![Setup Repository](images/setup-form-repository.png)

### Root of the form definition repository
Here is where you put the form definition file. In our case this zip file

    digireport-bonita-poc-part3-v0.zip

![Root of the Repository](images/root-form-definition-repository.png)

### Subdirectory of the form definition repository
The subdirectory will be created by the bonita engine and used by the DigitalForms app.

![Subdirectory of the Repository](images/subdirectory-form-definition-repository.png)

## Test Resources
Here is where you find all resources for the example used in DigitalForms-1.0.bos.
You will even find more form definition files and instances then actually used.

    digireport-bonita-poc-part1-v0.zip and digireport-bonita-poc-part2-v0.zip

aren't used in the example, but can be build in if you wan't to extend the example.

![Test Resources](images/test-ressources-digitalforms.png)

## The Workflow in BonitaSoft
You can import the DigitalForms-1.0.bos from the test resources in the project bonita-connector-digitalforms-impl.
With this file (DigitalForms-1.0.bos) everything is setup so that only the repository needs to be setup by your self.

### The DigitalForms Connector
The DigitalForms connector can be added and modified (repository parameter and parameters passed to the forms on the mobile devices). See picture below:

![Add Connector](images/add-connector-general-settings.png)

#### Set the Parameter for the Repository
These parameters musst be changed by your self.

![repository settings](images/digitalforms-repository-settings.png)

#### Specify the Parameter passed to the DigitalForms App on the Mobile Device
These parameters musst not be changed by your self, if you use the example inside DigitalForms-1.0.bos.
 
![form definition file](images/form-definition-file.png)

## Add Forms to the Workflow
A form definition (actually the instance of the form definition) is added as a document to the workflow.

### Set a name to the Form Definition
![step1](images/add-form-defintion-file-to-workflow-step1.png)

### Add the Form Definition to the Process
![Add form to workflow](images/add-form-defintion-file-to-workflow-step2.png)

## Bonita Rest Client
The Bonita Rest Client is a separate java project that is executed from within eclipse or any other IDE (could even be executed from the command line).
Just start this class (run as a java application):

    org.oss.bonita.client.BonitaClient


Here is [the project bonita-restclient](https://github.com/OpenSoftwareSolutions/bonita-restclient).

### Project
![Project Bonita Rest Client](images/project-bonita-restclient.png)

### Settings

* bonitaUrl=your bonita url
* bonitaUser=your user in the bonita process (normally walter.bates)
* bonitaPassword=the password (normally "bpm")
* cloudMandator=you find the name in the header of a form instance (protocolKind="bonita-poc-part3")
* cloudFileSuffix=files with certain suffix that you wan't to retrieve.
* cloudHost=your host name of the repository
* cloudUser=the user name 
* cloudPassword=the password

![Bonita Rest Client Properties](images/restclient-properties.png)

### Rest Bonita Client Implementation
![Implementation Bonita Rest Client](images/bonita-restclient-impl.png)