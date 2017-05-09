# Installation
- [Android studio](https://developer.android.com/studio/index.html?hl=ko)

# Overview

## Tutorial
- [Android](https://developer.android.com/training/index.html?hl=ko)
- [GCM](http://blog.saltfactory.net/implement-push-service-via-gcm/)
- [Socket](https://developer.android.com/reference/java/net/Socket.html)

## Gradle
```Java
apply plugin: 'com.android.application'
apply plugin: 'com.google.gms.google-services'


android {
    compileSdkVersion 23
    buildToolsVersion "23.0.3"

    defaultConfig {
        applicationId "com.example.googlemaptest"
        minSdkVersion 21
        targetSdkVersion 23
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    testCompile 'junit:junit:4.12'
    compile 'com.android.support:appcompat-v7:23.3.0'
    compile 'com.google.android.gms:play-services:8.4.0'
}
```

## Structure
![q](https://github.com/RaspberryHelper/Raspberry-Helper/blob/master/img/4.JPG)