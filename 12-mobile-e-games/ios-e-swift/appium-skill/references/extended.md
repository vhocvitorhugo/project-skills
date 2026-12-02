# Conteúdo modularizado

// Response: { "app_url": "lt://APP1234567890" }

UiAutomator2Options options = new UiAutomator2Options();
options.setPlatformName("android");
options.setDeviceName("Pixel 7");
options.setPlatformVersion("13");
options.setApp("lt://APP1234567890");  // from upload response
options.setAutomationName("UiAutomator2");

HashMap<String, Object> ltOptions = new HashMap<>();
ltOptions.put("w3c", true);
ltOptions.put("build", "Appium Build");
ltOptions.put("name", "Login Test");
ltOptions.put("isRealMobile", true);
ltOptions.put("video", true);
ltOptions.put("network", true);
options.setCapability("LT:Options", ltOptions);

String hub = "https://" + System.getenv("LT_USERNAME") + ":"
           + System.getenv("LT_ACCESS_KEY") + "@mobile-hub.lambdatest.com/wd/hub";
AndroidDriver driver = new AndroidDriver(new URL(hub), options);
```

### Test Status Reporting

```java
((JavascriptExecutor) driver).executeScript(
    "lambda-status=" + (testPassed ? "passed" : "failed")
);
```

## Validation Workflow

1. **Platform caps**: Correct automationName (UiAutomator2 / XCUITest)
2. **Locators**: AccessibilityId first, no absolute XPath
3. **Waits**: Explicit WebDriverWait, zero Thread.sleep()
4. **Gestures**: Use W3C Actions API, not deprecated TouchAction
5. **App upload**: Use `lt://` URL for cloud, local path for emulator
6. **Timeout**: 30s+ for real devices (slower than emulators)

## Quick Reference

| Task | Code |
|------|------|
| Start Appium server | `appium` (CLI); do not enable broad relaxed security by default |
| Install app | `driver.installApp("/path/to/app.apk")` |
| Launch app | `driver.activateApp("com.example.app")` |
| Background app | `driver.runAppInBackground(Duration.ofSeconds(5))` |
| Screenshot | `driver.getScreenshotAs(OutputType.FILE)` |
| Device orientation | `driver.rotate(ScreenOrientation.LANDSCAPE)` |
| Hide keyboard | `driver.hideKeyboard()` |
| Push file (Android) | `driver.pushFile("/sdcard/test.txt", bytes)` |
| Context switch | `driver.context("WEBVIEW_com.example")` |
| Get contexts | `driver.getContextHandles()` |

## Reference Files (Upstream Only)

All paths in this section require a separately reviewed upstream installation. Do not claim to have read them from this single-file copy. Cloud app upload, screenshots, video and network logs disclose application/data to the provider and may bill; obtain scoped authorization, use test accounts and redact secrets. Prefer local emulators when sufficient. The cloud credentials embedded in a hub URL are sensitive: never log that URL or include it in reports. Pin Appium/client/driver versions, restrict server binding and enable only explicitly needed insecure features.

| File | When to Read |
|------|-------------|
| `reference/cloud-integration.md` | App upload, real devices, capabilities |
| `reference/python-patterns.md` | Python + pytest-appium |
| `reference/javascript-patterns.md` | JS + WebdriverIO-Appium |
| `reference/ios-specific.md` | iOS-only patterns, XCUITest driver |
| `reference/hybrid-apps.md` | WebView testing, context switching |

## Deep Patterns → `reference/playbook.md`

| § | Section | Lines |
|---|---------|-------|
| 1 | Project Setup & Capabilities | Maven, Android/iOS options |
| 2 | BaseTest with Thread-Safe Driver | ThreadLocal, multi-platform |
| 3 | Cross-Platform Page Objects | AndroidFindBy/iOSXCUITFindBy |
| 4 | Advanced Gestures (W3C Actions) | Swipe, long press, pinch zoom, scroll |
| 5 | WebView & Hybrid App Testing | Context switching |
| 6 | Device Interactions | Files, notifications, clipboard, geo |
| 7 | Parallel Device Execution | Multi-device TestNG XML |
| 8 | LambdaTest Real Device Cloud | Cloud grid integration |
| 9 | CI/CD Integration | GitHub Actions, emulator runner |
| 10 | Debugging Quick-Reference | 12 common problems |
| 11 | Best Practices Checklist | 13 items |

## Limitations

- Use this skill only when the task clearly matches its upstream source and local project context.
- Verify commands, generated code, dependencies, credentials, and external service behavior before applying changes.
- Do not treat examples as a substitute for environment-specific tests, security review, or user approval for destructive or costly actions.
