# Tutorial

the complete tutorial is coming soon...

## The form editor
![DigitalForms Form Editor](images/digitalforms-form-editor.png)

### Definition file
![Example Definition File](images/example-form-definition-file.png)

### Instance file
![Example Instance of Form Definition](images/example-form-instance-file.png)

### Multi language files
![Example Multi Language File of a Form Definition](images/example-form-translation-file.png)

## The form app (DigitalForms)

### Download link of the app & installation
The iOS App it self can be downloaded from this location.

    itms-services://?action=download-manifest&url
    =https://dl.dropboxusercontent.com/s/vvz9l0srpv9qonu/DigitalForms.plist

(Paste the link and open the link from inside your iPhone or iPad and the app will be install.
You will be asked if you trust the provider during the app installation - just click yes.)

### Config.digi
With the config.digi inside the test resources of the project bonita-connector-digitalforms-impl (src/test/resources/config.digi) you will be able to set the parameters for your repository that you have setup so that DigitalForms can access your files in the repository.

The config.digi has the following content

    <credentials deviceId="E31ABAF9-FEB5-4D88-A9B0-F396568EB794" user="XYXY" password="XXYYY" urlPrefix="ftp" />

where the deviceId is the ID that the DigitalForms app will generate once you enter the settings in the app it self. The user is your repository user, password is the password according to your user and the urlPrefix is the subdomain of your repository domain --> (ftp.digireporting.com)

## The form definition repository

### Setup of the form definition repository
![Setup Repository](images/setup-form-repository.png)

### Root of the form definition repository
![Root of the Repository](images/root-form-definition-repository.png)

### Subdirectory of the form definition repository
![Subdirectory of the Repository](images/subdirectory-form-definition-repository.png)

### Test Resources
![Test Resources](images/test-ressources-digitalforms.png)

## The Workflow in BonitaSoft

### The connector

## Bonita Rest Client

### Project
![Project Bonita Rest Client](images/project-bonita-restclient.png)

### Settings
![Bonita Rest Client Properties](images/restclient-properties.png)

### Implementation
![Implementation Bonita Rest Client](images/bonita-restclient-impl.png)

### The retrieve of the processed forms on the mobile devices