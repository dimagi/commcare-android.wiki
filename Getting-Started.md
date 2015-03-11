# Setting up a Dev Environment

This guide will walk you through setting up a dev environment for CommCare Android using Android Studio. This guide presumes that you will want/need to make core changes to the app and provided libraries.

# Pre-Requisites

* GIT (Note: Android studio gets mad if you don't have git installed in a global location)
* Latest Java JDK 1.7 (note: JDK 1.8 may have compatibility problems, 1.7 is recommended)

# IDE

Download the latest version of [Android Studio](http://developer.android.com/sdk/index.html) from the Android SDK website and install it onto your local machine. All default parameters should work fine.

# Configuring your Project Workspace

* clone `commcare-odk` repository from github into a root project folder on your machine. 
* Start Android Studio and choose to import a project from Eclipse ADT. 
* Direct Android Studio to the previously cloned `commcare-odk` root download folder
* Choose to Create module from existing sources
* Accept all of the default options for the rest of the questions
* **EXCEPT DO NOT** import the commcare-odk/test-app/android-support-v4.jar as a lib
* Open the Project Settings for this project and make sure you are targeting the Google APIs, not Android

At this point Android Studio should display your project under the Project settings on the left pane.

## Fetching Libraries

CommCare Android depends on two foundation libraries to get started. Clone both of these projects below into the same root folder as the `commcare-odk` checkout.

* [CommCare](https://github.com/dimagi/commcare)
* [JavaRosa](https://github.com/dimagi/javarosa)

### External Library Dependencies

JavaRosa and CommCare both depend on some libraries that are not available in external build systems that will need to be checked out for the libraries to be functional.

* [Start by downloading the dependencies package from here](https://bitbucket.org/javarosa/javarosa/downloads/javarosa-dependencies-r3073.rar)
* Next, unpack that package directly _onto_ the `javarosa` folder checked out before. The package has a mirrored folder structure, and it will fill in the library dependencies of all of the subprojects.
* Check that this operation was successful by inspecting the `javarosa\lib` folder and ensuring that it has several .jar files inside

## Integrating Libraries

Now we need to configure our external library dependencies into the project

* Inside Android Studio, navigate to **File -> Project Structure**
* Under **Project Settings** select **Modules**
* Click on the "+" icon and choose **Import Module**
* Navigate to the root `javarosa` clone
* Choose "Create module from existing sources"
* You only need to select the "javarosa\core\src" directory for Android development
* Similarly you should only need to choose the libraries in the javarosa\lib folder
* Choose the default for all other options
* Click "+" again and choose to import module, this time selecting the `commcare` clone
* You will need to import both the "commcare\backend\src" directory and the "commcare\cases\src" directory
* commcare\backend depends on both commcare\cases and javarosa\core. commcare\cases depends on javarosa\core. These dependencies will need to be added as dependency Modules to these Modules under the Project Settings page
* You will need to add javarosa\core, commcare\cases\src, and commcare\backend\src as module dependencies of the commcare-odk/app module
## Configuring the CommCare Build



