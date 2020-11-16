## 预发环境配置

在android项目开发中，由于常常需要和后台人员调试接口，总是需要更改 **BaseUrl** 等环境配置文件、同时面对测试人员、或者上线需求等情况，又需要更改一些配置数据等情况。这些工作都是重复性的简单配置，有时又可能因为粗心大意而把打错环境的包，交给了测试人员等情况；作为android开发人员应当避免做这些徒劳而有重复性的工作。利用android studio的gradle可以很好的实现发包环境的更改和一些因为环境需要更改的配置文件。 

gradle配置方式有两种：1. **buildTypes**。 2. **productFlavors**。当然这两种方式也可以结合使用。下面我就来讲一下这两种方式的使用方法：

### buildTypes
**buildTypes**方式本身我们在新建一个项目时它就自动生成在gradle中。
```
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }

```
默认我们点击 **run app** 时，是走的 buildTypes下的debug配置。只是我们创建时，debug配置被隐藏了而已。
**buildTypes**是谷歌为我们提供的工程构建类型，默认情况下是**debug**和**release**两种模式。当然也可以自定义构建类型。

```

buildTypes {
        debug {
            debuggable true
            minifyEnabled true
            zipAlignEnabled true
            signingConfig signingConfigs.release //签名文件配置
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'

            applicationIdSuffix ".dev"//给包名添加后缀形成新的测试环境包名
            resValue ("integer", "ENVIRONMENT", "0")//自定义环境变量
            manifestPlaceholders = [
                    app_name : rootProject.ext.android['app_name'] + "开发",
//                    icon: "",
            ]
        }
        uat {
            debuggable true
            minifyEnabled true
            zipAlignEnabled true
            signingConfig signingConfigs.release
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'

            applicationIdSuffix ".uat"//给包名添加后缀形成新的测试环境包名
            resValue ("integer", "ENVIRONMENT", "1")//自定义环境变量
            manifestPlaceholders = [
                    app_name : rootProject.ext.android['app_name'] + "测试",
//                    icon: ""
            ]
        }
        release {
            debuggable false
            minifyEnabled true
            zipAlignEnabled true
            signingConfig signingConfigs.release
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
            resValue ("integer", "ENVIRONMENT", "2")//自定义环境变量
            manifestPlaceholders = [
                    app_name : rootProject.ext.android['app_name'],
            ]
        }
    }

```

上面代码就是多加了一个自定义**uat**构建类型，内部的字段属性使用方式如下：

### 属性
|属性 |描述|
|--|--|
|applicationIdSuffix        |应用程序标识后缀。|
|consumerProguardFiles      |ProGuard规则文件要包含在已发布的AAR中|
|debuggable                 |这个构建类型是否应该生成可调试的apk|
|embedMicroApp              |是否应使用此构建类型将链接的Android Wear应用程序嵌入到变体中|
|javaCompileOptions	    |配置Java编译选项|
|jniDebuggable	            |此构建类型是否配置为生成具有可调试本机代码的APK|
|manifestPlaceholders	    |明示占位符|
|minifyEnabled	            |是否为此构建类型启用了Minify|
|multiDexEnabled	    |是否为此变体启用了Multi-Dex|
|multiDexKeepFile	    |指定将被编译到主dex文件中的其他类的文本文件|
|multiDexKeepProguard	    |具有附加ProGuard规则的文本文件用于确定哪些类被编译到主dex文件中|
|name	                    |此构建类型的名称|
|proguardFiles	            |返回要使用的ProGuard配置文件|
|pseudoLocalesEnabled	    |是否在APK中生成伪语言环境|
|renderscriptDebuggable	    |构建类型是否配置为生成具有可调试RenderScript代码的apk|
|renderscriptOptimLevel	    |由renderscript编译器使用的优化级别|
|shrinkResources	    |是否启用未使用资源的收缩。默认值为false|
|signingConfig	            |签名配置|
|testCoverageEnabled	    |是否为此构建类型启用了测试覆盖率|
|useJack 弃用	            |是否应该使用实验杰克工具链|
|versionNameSuffix	    |版本名称后缀|
|zipAlignEnabled	    |zipalign是否启用此构建类型|

### 方法
|方法|描述|
|--|--|
|buildConfigField(type, name, value)	|向生成的BuildConfig类添加一个新字段。|
|consumerProguardFile(proguardFile)	|添加要包含在已发布的AAR中的proguard规则文件。|
|consumerProguardFiles(proguardFiles)	|添加要包含在已发布的AAR中的proguard规则文件。|
|externalNativeBuild(action)	        |配置本机构建选项。|
|initWith(that)	                        |从给定的构建类型复制所有属性。|
|proguardFile(proguardFile)	        |添加一个新的ProGuard配置文件。|
|proguardFiles(files)	                |添加新的ProGuard配置文件。|
|resValue(type, name, value)	        |添加新生成的资源。|
|resValue(type, name, value)	        |添加新生成的资源。|
|setProguardFiles(proguardFileIterable)	|设置ProGuard配置文件。|

值得注意的是 **resValue** 的使用方式，通过此方式。会在**gradleresValues**文件夹下生成一个String.xml文件。
可以通过 **context.getResources().getString()** 或 **context.getResources().getInteger()**等方式获取。
如下图所示可通过**build Variants**配置当前构建类型：

![](https://github.com/tangbei/android-component/blob/master/readme_img/env3.png)

通过上图切换构建类型后，即可**run app**生成对应的环境包。当然在切换环境时如果有自定义的构建类型，则需要配置相应的签名文件。

如果项目中使用到LeakCanary检测工具。会在release或自定义构件类型下，报错：

![](https://github.com/tangbei/android-component/blob/master/readme_img/env4.png)

解决方案在自定义构建类型下添加：**debuggable true**属性。

### productFlavors
**productFlavors**模式其实我们在分渠道打包时也会用到，预发布环境即可利用该方式：

```

productFlavors {
        //开发环境
        develop {
            buildConfigField "Integer", "ENV_TYPE", "1"
            applicationIdSuffix ".develop"
            manifestPlaceholders = [
                    app_name : rootProject.ext.android['app_name'] + "开发",
            ]
        }
        //测试环境
        uat {
            buildConfigField "Integer", "ENV_TYPE", "2"
            applicationIdSuffix ".uat"
            manifestPlaceholders = [
                    app_name : rootProject.ext.android['app_name'] + "测试",
            ]
        }
        //生产环境
        online {
            buildConfigField "Integer", "ENV_TYPE", "3"
            applicationId rootProject.ext.android['applicationId']
            manifestPlaceholders = [
                    app_name : rootProject.ext.android['app_name'],
            ]
        }
    }

```
通过上面的方式即可实现，预发布环境的分渠道打包。同时在即时编译条件下，通过对**Build Variants**的设置也能对构建类型和渠道包的设置。打出即时编译的目标环境包。


