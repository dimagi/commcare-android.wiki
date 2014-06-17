= Setting up a Development Environment =

CommCare ODK has four major dependencies to set up, two of which can be imported as plain java libraries, one of which must be included as an android library project. Whether you wish to include libraries or source for the first two dependencies will depend on your needs, and both setups are described here.

All of these builds can alternatively be performed with Apache Ant, but only the more common eclipse instructions are included. The ant instructions should essentially work out of the box if the eclipse instructions are followed, however.

== Configuring CommCare and JavaRosa sources ==
If you are planning on simply importing these libraries, skip to the next section.

The clearest method of setting up these libraries is to simply follow the j2me client instructions from https://bitbucket.org/commcare/commcare/wiki/devsetup , although that process will involve a great deal of configuration specific to J2ME Environments.

Alternatively, you can simply follow all of the checkout and library setup instructions from that process, and only import the platform independent eclipse projects into eclipse, which should be the following list

* javarosa\core
* commcare\backend
* commcare\cases

== Configuring CommCare and JavaRosa Libraries ==

If you're following the from-source directions above, skip this section. 

Otherwise, navigate to [[http://build.dimagi.com:250/|the dimagi build server]] find the following projects and download the artifacts associated with the version of CommCare you will be developing from

* **CommCare N.M** -> **commcare-libraries.jar**
* **JavaRosa Core Library - CommCare N.M Fork** -> **javarosa-libraries.jar**

You'll be including these in the libraries for the android projects.

== Prerequisites ==

First, download and configure the [[http://developer.android.com|Android SDK Environment]] from the Android developer page. A more direct link would be included, but the location changes sufficiently often to make that a bad idea. You should install all APIs, even out of date ones, as most are necessary to build certain parts of the project.

Make sure to include the Google API's for the range of devices you want to develop for.

Once you've configured the Android dev environment, download [[https://bitbucket.org/commcare/opendatakit.collect|the OpenDataKit Collect]] library fork and import the project into eclipse. 

By default this project assumes you're compiling javarosa from source. If you're using a library, you should add it to the build path.

== Configuring CommCare ODK ==

Check out CommCare ODK to the same root folder as the OpenDataKit checkout. In eclipse, import all projects found in the CommCare ODK repo checkout. Also ensure that the checkout of CCODK and ODK are using the same branch (**commcare_2.0** for example) and that the are compatible with the CommCare and JavaRosa libraries. 

If you're compiling from source, the project should now be buildable. If you're using the jar libraries, you'll need to include the commcare library jar into the commcare odk project libraries.

== Common Installation Issues and Notes ==

Sometimes the opendatakit.collect library will be imported as ODK Collect (apparently due to Eclipse versioning), breaking the linkage between commcare-odk and collect. You can fix this by opening the build path of the commcare-odk libary, removing the broken reference, and adding a reference to your library.

You will need to add the android-support-v4.jar from the Google SDK - you can read more about this [[http://stackoverflow.com/questions/8543225/android-support-library-v4-getting-the-source-and-attaching-it-to-the-library|here]]. You'll need to import this as an existing project, then add it to commcare-odk's class path.

Both ODK Collect and commcare-odk need this package - however, you should make sure that the android-support-v4.jar is NOT imported from ODK Collect. This will cause there to be two verisons, causing a crash during runtime and manifesting as a LogCat output mentioning multiple dex libraries.

If you are not building from source, you will need to remove references to packages javarosa-core, org.commcare, and org.commcare.cases (instead adding the references to commcare-libraries.jar and javarosa-libraries.jar)

In another terrible quirk of the Android libraries we use, commcare-odk requires the armeabi folder to be in two places (this builds into your lib folder). If you encounter a crash mentioning "Couldn't load stlport_shared" then you should copy the contents of your lib/armeabi folder into a new folder called libs/armeabi (same root as lib)

= Setting up Build Target =

For CommCare ODK you will want to build to an Android device. If you're having problems with the getting the Android A500 to appear as a valid target in Eclipse check out [[http://www.davinciunltd.com/2011/10/hacking-the-adb-usb-driver-for-acer-a500|this guide]].