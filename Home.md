## 1.import and use SDK
### 1.1	导入module工程fitpolosupport
### 1.2	配置settings.gradle文件，引用fitpolosupport工程：

	include ':app',':fitpolosupport'

### 1.3	编辑主工程的build.gradle文件：

	dependencies {
	    compile fileTree(dir: 'libs', include: ['*.jar'])  
	    compile project(path: ':fitpolosupport')
	}

### 1.4	在工程初始化时导入sdk：

	public class BaseApplication extends Application {
	    @Override
	    public void onCreate() {
	        super.onCreate();
	        // 初始化
	        Fitpolo.init(this);
	    }
	}


## 2.function Introduction
### 2.1	