# 自动连点器无障碍服务原生插件

## 说明

此插件用于在uni-app中实现基于Android无障碍服务的自动点击功能。

## 目录结构

```
nativeplugins/
└── AutoClicker-AccessibilityService/
    ├── android/
    │   ├── src/
    │   │   └── main/
    │   │       ├── java/
    │   │       │   └── io/
    │   │       │       └── dcloud/
    │   │       │           └── uniplugin/
    │   │       │               └── autoclicker/
    │   │       │                   ├── AutoClickerModule.java
    │   │       │                   └── AutoClickService.java
    │   │       └── res/
    │   │           └── xml/
    │   │               └── accessibility_service_config.xml
    │   └── build.gradle
    └── package.json
```

## 实现步骤

### 1. 创建 package.json

在 `nativeplugins/AutoClicker-AccessibilityService/` 目录下创建 `package.json`：

```json
{
  "name": "AutoClicker-AccessibilityService",
  "id": "AutoClicker-AccessibilityService",
  "version": "1.0.0",
  "description": "自动连点器无障碍服务插件",
  "_dp_type": "nativeplugin",
  "_dp_nativeplugin": {
    "android": {
      "plugins": [
        {
          "type": "module",
          "name": "AutoClicker-AccessibilityService",
          "class": "io.dcloud.uniplugin.autoclicker.AutoClickerModule"
        }
      ],
      "integrateType": "aar",
      "dependencies": [],
      "permissions": [
        "android.permission.BIND_ACCESSIBILITY_SERVICE",
        "android.permission.SYSTEM_ALERT_WINDOW"
      ]
    }
  }
}
```

### 2. 创建无障碍服务配置

在 `android/src/main/res/xml/accessibility_service_config.xml`：

```xml
<?xml version="1.0" encoding="utf-8"?>
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:description="@string/accessibility_service_description"
    android:packageNames=""
    android:accessibilityEventTypes="typeAllMask"
    android:accessibilityFlags="flagDefault|flagRetrieveInteractiveWindows"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:notificationTimeout="100"
    android:canRetrieveWindowContent="true"
    android:settingsActivity="io.dcloud.uniplugin.autoclicker.SettingsActivity" />
```

### 3. 在 AndroidManifest.xml 中注册服务

需要在原生项目的 `AndroidManifest.xml` 中添加：

```xml
<service
    android:name="io.dcloud.uniplugin.autoclicker.AutoClickService"
    android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
    android:exported="false">
    <intent-filter>
        <action android:name="android.accessibilityservice.AccessibilityService" />
    </intent-filter>
    <meta-data
        android:name="android.accessibilityservice"
        android:resource="@xml/accessibility_service_config" />
</service>
```

### 4. 实现 AutoClickService.java

```java
package io.dcloud.uniplugin.autoclicker;

import android.accessibilityservice.AccessibilityService;
import android.accessibilityservice.GestureDescription;
import android.graphics.Path;
import android.os.Build;
import android.view.accessibility.AccessibilityEvent;

public class AutoClickService extends AccessibilityService {
    private static AutoClickService instance;
    
    public static AutoClickService getInstance() {
        return instance;
    }
    
    @Override
    public void onAccessibilityEvent(AccessibilityEvent event) {
        // 处理无障碍事件
    }
    
    @Override
    public void onInterrupt() {
        // 服务中断
    }
    
    @Override
    protected void onServiceConnected() {
        super.onServiceConnected();
        instance = this;
    }
    
    public boolean performClick(int x, int y) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N) {
            Path path = new Path();
            path.moveTo(x, y);
            GestureDescription.Builder builder = new GestureDescription.Builder();
            builder.addStroke(new GestureDescription.StrokeDescription(path, 0, 100));
            GestureDescription gesture = builder.build();
            return dispatchGesture(gesture, new GestureResultCallback() {
                @Override
                public void onCompleted(GestureDescription gestureDescription) {
                    super.onCompleted(gestureDescription);
                }
                
                @Override
                public void onCancelled(GestureDescription gestureDescription) {
                    super.onCancelled(gestureDescription);
                }
            }, null);
        }
        return false;
    }
    
    public boolean isServiceEnabled() {
        return instance != null;
    }
}
```

### 5. 实现 AutoClickerModule.java

```java
package io.dcloud.uniplugin.autoclicker;

import android.content.Intent;
import android.provider.Settings;
import com.alibaba.fastjson.JSONObject;
import io.dcloud.feature.uniapp.annotation.UniJSMethod;
import io.dcloud.feature.uniapp.bridge.UniJSCallback;
import io.dcloud.feature.uniapp.common.UniModule;

public class AutoClickerModule extends UniModule {
    
    @UniJSMethod(uiThread = true)
    public void isServiceEnabled(UniJSCallback callback) {
        boolean enabled = AutoClickService.getInstance() != null 
            && AutoClickService.getInstance().isServiceEnabled();
        JSONObject result = new JSONObject();
        result.put("enabled", enabled);
        if (callback != null) {
            callback.invoke(result);
        }
    }
    
    @UniJSMethod(uiThread = true)
    public void openSettings() {
        Intent intent = new Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS);
        mUniSDKInstance.getContext().startActivity(intent);
    }
    
    @UniJSMethod(uiThread = false)
    public void performClick(JSONObject options, UniJSCallback callback) {
        int x = options.getIntValue("x");
        int y = options.getIntValue("y");
        
        AutoClickService service = AutoClickService.getInstance();
        if (service == null) {
            JSONObject result = new JSONObject();
            result.put("success", false);
            result.put("message", "无障碍服务未启用");
            if (callback != null) {
                callback.invoke(result);
            }
            return;
        }
        
        boolean success = service.performClick(x, y);
        JSONObject result = new JSONObject();
        result.put("success", success);
        if (callback != null) {
            callback.invoke(result);
        }
    }
    
    @UniJSMethod(uiThread = false)
    public void stopClick() {
        // 停止点击逻辑
    }
}
```

## 注意事项

1. **权限要求**：需要用户手动在系统设置中启用无障碍服务
2. **Android版本**：手势模拟功能需要 Android 7.0 (API 24) 及以上
3. **安全限制**：某些应用可能阻止无障碍服务的点击操作
4. **性能影响**：频繁点击可能影响设备性能

## 快速开始

### 步骤1：在HBuilderX中配置原生插件

1. 打开 HBuilderX
2. 右键点击项目根目录
3. 选择 **原生插件** -> **本地插件**
4. 点击 **选择**，选择 `nativeplugins/AutoClicker-AccessibilityService` 目录
5. 插件会自动识别 `package.json` 配置

### 步骤2：打包自定义基座

**重要**：必须打包自定义基座，否则原生插件不会生效！

1. 在 HBuilderX 中，点击 **运行** -> **运行到手机或模拟器** -> **制作自定义调试基座**
2. 等待打包完成（可能需要几分钟）
3. 打包完成后会自动安装到连接的设备

### 步骤3：启用无障碍服务

1. 安装自定义基座后，打开应用
2. 进入"自动连点器"页面
3. 点击"前往设置"按钮
4. 在系统无障碍设置中找到您的应用（应用名称：uniappTest）
5. 打开开关启用无障碍服务
6. 返回应用，服务状态应显示"已启用"

### 步骤4：使用自动点击功能

1. 设置点击间隔（毫秒）
2. 设置点击次数（0表示无限次）
3. 设置点击坐标（X和Y）
4. 点击"开始点击"按钮

## 文件说明

所有必要的文件已经创建完成：

- ✅ `package.json` - 插件配置文件
- ✅ `android/src/main/java/.../AutoClickService.java` - 无障碍服务实现
- ✅ `android/src/main/java/.../AutoClickerModule.java` - uni-app模块接口
- ✅ `android/src/main/res/xml/accessibility_service_config.xml` - 服务配置
- ✅ `android/src/main/res/values/strings.xml` - 字符串资源
- ✅ `android/build.gradle` - 构建配置

## 常见问题

### Q: 在无障碍设置中找不到应用？

**A:** 请确保：
1. 已经打包了自定义基座（不是普通运行）
2. 已经正确配置了原生插件
3. 检查 `manifest.json` 中的服务声明是否正确
4. 尝试卸载应用后重新安装自定义基座

### Q: 服务显示但无法启用？

**A:** 
1. 某些设备需要在"应用详情"中允许"受限制的设置"
2. 检查是否被安全软件拦截
3. 某些品牌手机（如华为、小米）可能有额外的安全设置

### Q: 点击没有反应？

**A:**
1. 确保无障碍服务已启用
2. 检查坐标是否正确（需要在屏幕范围内）
3. Android 7.0以下不支持手势模拟
4. 某些应用可能阻止无障碍服务的操作

## 注意事项

1. **权限要求**：需要用户手动在系统设置中启用无障碍服务
2. **Android版本**：手势模拟功能需要 Android 7.0 (API 24) 及以上
3. **安全限制**：某些应用可能阻止无障碍服务的点击操作
4. **性能影响**：频繁点击可能影响设备性能
5. **必须打包自定义基座**：普通运行不会包含原生插件代码

