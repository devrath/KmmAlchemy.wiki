```kotlin
  🗂️ Code
  |
  |-- 📁 androidApp
  |   |
  |   |-- 🗃️ src
  |   |-- build.gradle.kts   
  |
  |   
  |-- 📁 iosApp
  |   |
  |   |-- 🗃️ iosApp
  |   |-- 🗃️ iosApp.xcodeproj
  |   |-- 🗃️ iosApp.xcworkspace  
  |   |-- 🗃️ Pods  
  |   |-- 🗒️ Podfile 
  |   |-- 🗒️ Podfile.lock
  |
  |
  |-- 📁 shared
  |   |
  |   |-- 🗃️ src
  |       |
  |       |-- androidMain
  |       |-- commonMain
  |       |-- iosMain
  |       |-- build.gradle.kts
  | 
  |-- build.gradle.kts
  |-- settings.gradle.kts
  |---------------------------
```


## `shared folder`
* It contains modules such as `androidMain`, `commonMain`, `iosMain` 
* All these modules use kotlin and notice even the `iosMain` also contains kotlin.
* Significance of each module
  * `commonMain`
    * Here we put the common code which is the same on both platforms.
    * Making an `Http` call, Say this is how we define how to make `Http` call 
  * `iosMain` & `androidMain`
    * This also contains a shared code, But a shared code that differs a bit in each way.
    