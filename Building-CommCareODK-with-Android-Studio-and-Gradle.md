# Building CommCareODK

As of July 23rd 2015, all Dimagi mobile devs build CommCareODK using Android Studio and its Gradle automation framework.

## Prerequisites

The most recent version of [Android Studio](https://developer.android.com/sdk/index.html)

[Android API 22](https://developer.android.com/about/versions/android-5.1.html) (Lollipop) via the Android SDK manager within Android Studio

## Repositories
Clone [commcare-odk](https://github.com/dimagi/commcare-odk/) (this repo) into your workspace
Clone [commcare](https://github.com/dimagi/commcare/) into the same directory
Clone [javarosa](https://github.com/dimagi/javarosa/) into the same directory

You should have commcare-odk, commcare, and javarosa directories at the same top-level folder

## Importing the Project

Open Android Studio

Select "Import project (Eclipse ADT, Gradle, etc)

Select the commcare-odk folder

Select "OK" when asked if you want to use the current Gradle

You may be prompted with an error concerning android-support.v4 - select the "Sync now" option in Android studio and this should be resolved.

You should now be able to build and run CommCareODK