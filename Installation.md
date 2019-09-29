# Installation

## 1. Add Jitpack to your Gradle(Project)
    allprojects {
     repositories {
		...
		maven { url 'https://jitpack.io' }
	      }
        }

## 2. Add the library to your Gradle(app) dependancies
    dependencies {  
        ...  
        implementation 'com.github.G-Corporation:RetrofitHelper:1.1.5'
    }