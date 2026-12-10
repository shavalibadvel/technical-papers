# Appium Fundamentals 


## 1. Introduction to Appium

**Definition:** Appium is an **open-source, cross-platform UI automation framework** for mobile, desktop, and TV applications. It lets you write tests in any language (Java, Python, JavaScript, Ruby, C#, etc.) against a single, unified **W3C WebDriver API**, while platform-specific **drivers** translate those commands into real automation on Android, iOS, and other platforms[reference:0].

Appium's core design goals are:
- Provide platform-specific automation under a **single, cross-platform standard API**.
- Make that API accessible from **any programming language** via client libraries.
- Allow the community to build and extend drivers and plugins easily[reference:1].

### Example 1.1 — What Appium is (and is not)

| Appium **is** | Appium **is not** |
|---|---|
| A cross-platform automation **framework** | A test runner (use JUnit, PyTest, Jest, etc.) |
| Built on the **W3C WebDriver** standard | A record-and-playback tool by default |
| **Driver-based** (one driver per platform) | Limited to mobile (supports desktop/TV too) |
| Language-agnostic (official clients for 5+ languages) | A replacement for native frameworks (it wraps them) |

### Example 1.2 — The Appium ecosystem at a glance

```
Your Test Code (Java/Python/JS/…)
        │  W3C WebDriver HTTP commands
        ▼
   Appium Server  ←── Appium Inspector (element finding / code recording)
        │
        ├── UiAutomator2 Driver  →  Android
        ├── XCUITest Driver       →  iOS
        ├── Espresso Driver       →  Android (gray-box, optional)
        ├── Mac2 Driver           →  macOS
        └── Windows Driver        →  Windows desktop
```

### Example 1.3 — Your first Appium script (JavaScript / WebdriverIO)

```javascript
// first-test.js — minimal Appium session
import { remote } from 'webdriverio';

const capabilities = {
  platformName: 'Android',
  'appium:automationName': 'UiAutomator2',
  'appium:deviceName': 'Android Emulator',
  'appium:app': '/path/to/app.apk',
};

const driver = await remote({
  hostname: 'localhost',
  port: 4723,                  // no /wd/hub suffix in Appium 2/3
  capabilities,
});

const el = await driver.$('id=com.example.app:id/emailInput');
await el.setValue('qa@example.com');
await driver.deleteSession();
```

---

## 2. Appium Architecture

**Definition:** Appium uses a **client–server architecture** built on the **W3C WebDriver** protocol. The **client** (your test code) sends HTTP commands to the **Appium server**, which routes them to the correct **platform driver**; the driver translates the command into native automation actions on the device and returns the result[reference:2][reference:3].

Historically, Appium used the **JSON Wire Protocol**; modern Appium (2.x and 3.x) uses **W3C WebDriver only** — JSONWP support was removed[reference:4]. In Appium 2+, the server moved from `/wd/hub` to the **root path**, and non-standard capabilities require the `appium:` prefix[reference:5].

### Example 2.1 — The three layers

| Layer | What it is | Example |
|---|---|---|
| **Client** | Language-specific library that sends WebDriver commands | `Appium-Python-Client`, `webdriverio`, `io.appium:java-client` |
| **Server** | HTTP server that receives commands and manages sessions | `appium` (default `http://127.0.0.1:4723`) |
| **Driver** | Platform-specific automation implementation | `uiautomator2`, `xcuitest`, `espresso` |

### Example 2.2 — Request/response flow

```
Test script                    Appium Server                 Driver               Device
    │                               │                          │                    │
    │  POST /session                │                          │                    │
    │  (capabilities)               │                          │                    │
    ├──────────────────────────────►│  select driver           │                    │
    │                               ├─────────────────────────►│  create session    │
    │                               │                          ├───────────────────►│
    │                               │                          │                    │
    │  POST /session/{id}/element   │                          │                    │
    ├──────────────────────────────►├─────────────────────────►│  find element      │
    │                               │                          ├───────────────────►│
    │◄──────────────────────────────┤◄─────────────────────────┤◄───────────────────┤
    │  { "element-id": "..." }      │                          │                    │
```

### Example 2.3 — What the client actually sends (raw HTTP)

```http
POST http://127.0.0.1:4723/session
Content-Type: application/json

{
  "capabilities": {
    "alwaysMatch": {
      "platformName": "Android",
      "appium:automationName": "UiAutomator2",
      "appium:deviceName": "Pixel_7_API_34",
      "appium:app": "/path/to/app.apk"
    }
  }
}
```

The server responds with a `sessionId`, and every subsequent command includes that ID in the path (`/session/{sessionId}/...`).

### Example 2.4 — Driver selection via `automationName`

The **`appium:automationName`** capability determines which driver handles the session:

| `automationName` | Platform | Driver |
|---|---|---|
| `UiAutomator2` | Android | UiAutomator2 |
| `Espresso` | Android | Espresso (gray-box) |
| `XCUITest` | iOS | XCUITest |
| `Mac2` | macOS | Mac2 |
| `Windows` | Windows | Windows |

---

## 3. Appium Server

**Definition:** The **Appium server** is a Node.js HTTP server that listens for W3C WebDriver commands, creates and manages automation sessions, selects the correct driver based on capabilities, and routes commands to that driver. In Appium 2+, drivers are **installed separately** and the server itself is lightweight[reference:6][reference:7].

### Example 3.1 — Install and start the server

```bash
# Install Appium globally (Appium 2/3)
npm install -g appium

# Install the drivers you need
appium driver install uiautomator2     # Android
appium driver install xcuitest        # iOS (macOS only)

# List installed drivers
appium driver list

# Start the server (default: http://127.0.0.1:4723)
appium
```

> **Note:** In Appium 2+, the endpoint is `http://127.0.0.1:4723` — there is **no `/wd/hub` suffix** (that suffix belongs to Appium 1)[reference:8].

### Example 3.2 — Common server flags

| Flag | Purpose | Example |
|---|---|---|
| `--port` / `-p` | Change listening port | `appium -p 4725` |
| `--address` / `-a` | Bind to a specific address | `appium -a 0.0.0.0` |
| `--log` / `-g` | Write logs to a file | `appium -g appium.log` |
| `--allow-insecure` | Opt into insecure features (Appium 3 requires a scoped prefix) | `appium --allow-insecure=uiautomator2:adb_shell`[reference:9] |
| `--relaxed-security` | Allow all insecure features (avoid in production) | `appium --relaxed-security` |

### Example 3.3 — Verify the server is running

```bash
# Check the server status endpoint
curl http://127.0.0.1:4723/status
```

Expected response (simplified):
```json
{
  "value": {
    "ready": true,
    "message": "The server is ready to accept new connections",
    "build": { "version": "3.x.x" }
  }
}
```

### Example 3.4 — Server architecture (Appium 2+)

```
┌─────────────────────────────────────────────┐
│              Appium Server                  │
│  ┌───────────────────────────────────────┐  │
│  │         HTTP / W3C WebDriver          │  │
│  │         (Express + routing)           │  │
│  └───────────────────────────────────────┘  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │Driver Mgr│  │ Plugin   │  │ Session  │  │
│  │          │  │  Mgr     │  │  Mgr     │  │
│  └──────────┘  └──────────┘  └──────────┘  │
│         │            │            │         │
│         ▼            ▼            ▼         │
│   UiAutomator2   XCUITest    Espresso      │
│    (driver)      (driver)    (driver)      │
└─────────────────────────────────────────────┘
```

---

## 4. Appium Inspector

**Definition:** Appium Inspector is a **companion GUI tool** for Appium. It connects to a running Appium server, lets you **inspect the UI hierarchy** of a mobile app, view element properties (ID, class, text, bounds, XPath), and **record actions** into code for multiple Appium clients[reference:10][reference:11].

> **Important:** The Inspector **cannot function without an Appium server**. You must have a server running (local or remote) before you can inspect an app[reference:12].

### Example 4.1 — What Inspector shows you

| Panel / Feature | What it does |
|---|---|
| **UI hierarchy tree** | Displays the full element tree of the current screen |
| **Selected Element** | Shows all attributes of the tapped element (ID, class, text, bounds, XPath, CSS selector) |
| **Source / XML** | Raw XML page source of the app |
| **Search** | Find elements by XPath, ID, accessibility ID, or class |
| **Action recorder** | Records taps, swipes, and text entry and generates client code |
| **Driver-specific controls** | Hardware buttons, window switcher, display discovery[reference:13] |

### Example 4.2 — Typical inspection workflow

```
1. Start Appium server  →  appium
2. Launch Inspector     →  open the desktop app (or the plugin inside Appium)
3. Configure capabilities:
      platformName      = Android
      automationName    = UiAutomator2
      deviceName        = Pixel_7_API_34
      app               = /path/to/app.apk
4. Click "Start Session"
5. Tap an element in the hierarchy tree
6. Read its attributes:
      resource-id = com.example.app:id/loginButton
      text        = "Log In"
      bounds      = [120,1840][960,1960]
      XPath       = //android.widget.Button[@resource-id="com.example.app:id/loginButton"]
7. Copy the locator into your test code
8. (Optional) Use the recorder to generate a code snippet
```

### Example 4.3 — Locator priority (what to prefer in Inspector)

When choosing a locator from Inspector, prefer in this order:

1. **Accessibility ID** (`content-desc` on Android, `name`/`label` on iOS) — most stable cross-platform.
2. **Resource ID** (`resource-id` on Android) — stable, app-specific.
3. **Class name + index** — acceptable for lists.
4. **XPath** — powerful but brittle; use only when nothing else works.
5. **Text** — fine for assertions, risky for actions (changes with localization).

### Example 4.4 — Inspector vs. manual source dump

| Task | Inspector | Manual (ADB / Xcode) |
|---|---|---|
| See full hierarchy | ✅ Visual tree | ❌ Raw XML only |
| Tap-to-inspect element | ✅ One click | ❌ Parse XML manually |
| Record actions to code | ✅ Built-in | ❌ Not available |
| Works without a server | ❌ Needs server | ✅ ADB `uiautomator dump` works offline |

---

## 5. Appium Client

**Definition:** An **Appium client** is a language-specific library that implements the W3C WebDriver protocol and provides idiomatic APIs for writing Appium tests. The client sends HTTP commands to the Appium server; you rarely write raw HTTP yourself[reference:14].

The Appium team maintains official clients for **Java, Python, Ruby, and .NET**; **WebdriverIO** (JavaScript/TypeScript) is the recommended JS client and is widely used in the Appium ecosystem[reference:15].

### Example 5.1 — Official and popular clients

| Language | Client | Install |
|---|---|---|
| **Java** | `io.appium:java-client` | Maven: `<groupId>io.appium</groupId><artifactId>java-client</artifactId>`[reference:16] |
| **Python** | `Appium-Python-Client` | `pip install Appium-Python-Client`[reference:17] |
| **JavaScript** | `webdriverio` | `npm init wdio@latest .`[reference:18] |
| **Ruby** | `appium_lib_core` | `gem install appium_lib_core`[reference:19] |
| **.NET** | `Appium.WebDriver` | `dotnet add package Appium.WebDriver`[reference:20] |

### Example 5.2 — Python client (minimal test)

```python
# test_login.py — Python + Appium-Python-Client + PyTest
import pytest
from appium import webdriver
from appium.options.android import UiAutomator2Options
from appium.webdriver.common.appiumby import AppiumBy

@pytest.fixture
def driver():
    options = UiAutomator2Options()
    options.platform_name = "Android"
    options.device_name = "Pixel_7_API_34"
    options.app = "/path/to/app.apk"

    driver = webdriver.Remote("http://127.0.0.1:4723", options=options)
    yield driver
    driver.quit()

def test_valid_login(driver):
    driver.find_element(AppiumBy.ID, "com.example.app:id/emailInput").send_keys("qa@example.com")
    driver.find_element(AppiumBy.ID, "com.example.app:id/passwordInput").send_keys("Str0ng!Pass")
    driver.find_element(AppiumBy.ID, "com.example.app:id/submitButton").click()

    header = driver.find_element(AppiumBy.ID, "com.example.app:id/homeHeader")
    assert header.is_displayed()
```

### Example 5.3 — Java client (Maven + JUnit 5)

```java
// LoginTest.java — Java + io.appium:java-client
import io.appium.java_client.android.AndroidDriver;
import io.appium.java_client.android.options.UiAutomator2Options;
import org.junit.jupiter.api.*;
import org.openqa.selenium.By;

import java.net.URL;

class LoginTest {

    static AndroidDriver driver;

    @BeforeAll
    static void setUp() throws Exception {
        UiAutomator2Options options = new UiAutomator2Options()
            .setDeviceName("Pixel_7_API_34")
            .setApp("/path/to/app.apk");

        driver = new AndroidDriver(new URL("http://127.0.0.1:4723"), options);
    }

    @Test
    void validCredentialsNavigateToHome() {
        driver.findElement(By.id("com.example.app:id/emailInput")).sendKeys("qa@example.com");
        driver.findElement(By.id("com.example.app:id/passwordInput")).sendKeys("Str0ng!Pass");
        driver.findElement(By.id("com.example.app:id/submitButton")).click();

        Assertions.assertTrue(
            driver.findElement(By.id("com.example.app:id/homeHeader")).isDisplayed()
        );
    }

    @AfterAll
    static void tearDown() {
        if (driver != null) driver.quit();
    }
}
```

### Example 5.4 — JavaScript client (WebdriverIO)

```javascript
// login.test.js — WebdriverIO (JavaScript/TypeScript)
import { remote } from 'webdriverio';

const capabilities = {
  platformName: 'Android',
  'appium:automationName': 'UiAutomator2',
  'appium:deviceName': 'Pixel_7_API_34',
  'appium:app': '/path/to/app.apk',
};

describe('Login flow', () => {
  let driver;

  before(async () => {
    driver = await remote({ hostname: 'localhost', port: 4723, capabilities });
  });

  after(async () => {
    await driver.deleteSession();
  });

  it('logs in with valid credentials', async () => {
    await (await driver.$('id=com.example.app:id/emailInput')).setValue('qa@example.com');
    await (await driver.$('id=com.example.app:id/passwordInput')).setValue('Str0ng!Pass');
    await (await driver.$('id=com.example.app:id/submitButton')).click();

    await expect(driver.$('id=com.example.app:id/homeHeader')).toBeDisplayed();
  });
});
```

---

## 6. Appium Setup

**Definition:** Appium setup is the process of installing the **Appium server**, installing the **platform drivers**, and verifying that all **system prerequisites** (Node.js, Java JDK, Android SDK / Xcode) are correctly configured. In Appium 2+, drivers are installed and versioned **separately** from the server[reference:21][reference:22].

### Example 6.1 — Prerequisites checklist

| Requirement | Why it matters | Verify |
|---|---|---|
| **Node.js** (v20+ for Appium 3) | Runs the Appium server | `node -v` |
| **npm** | Installs Appium and drivers | `npm -v` |
| **Java JDK** (JDK 17 recommended) | Required by UiAutomator2 | `java -version` |
| **`JAVA_HOME`** | Points to the JDK home | `echo $JAVA_HOME` (Mac/Linux) |
| **Android Studio + SDK** | Provides Android tools and emulator | Android Studio installed |
| **`ANDROID_HOME`** | Points to the Android SDK | `echo $ANDROID_HOME` |
| **Xcode** (macOS only) | Required for iOS/XCUITest | `xcodebuild -version` |

### Example 6.2 — Full install sequence

```bash
# 1) Install Appium globally
npm install -g appium

# 2) Install drivers
appium driver install uiautomator2      # Android
appium driver install xcuitest         # iOS (macOS only)

# 3) Verify drivers
appium driver list

# 4) Run the environment doctor for Android
appium driver doctor uiautomator2
# "0 required fixes needed" = Android setup is complete[reference:23]

# 5) Start the server
appium
```

### Example 6.3 — What `appium driver doctor` checks

The doctor validates:
- `ANDROID_HOME` is set and points to a valid SDK.
- `JAVA_HOME` is set and points to a JDK (not a JRE).
- Android SDK **platform-tools** and **build-tools** are installed.
- `adb` is available.
- The `uiautomator2` driver can locate the SDK and JDK.

```bash
appium driver doctor uiautomator2
```

Output (healthy):
```
INFO AppiumDoctor ### Diagnostic starting ###
INFO AppiumDoctor  ✔ ANDROID_HOME is set to: /Users/me/Library/Android/sdk
INFO AppiumDoctor  ✔ JAVA_HOME is set to: /Library/Java/JavaVirtualMachines/temurin-17.jdk/Contents/Home
INFO AppiumDoctor  ✔ adb exists at: /Users/me/Library/Android/sdk/platform-tools/adb
INFO AppiumDoctor  ✔ Android SDK platform-tools are installed
INFO AppiumDoctor  ✔ Android SDK build-tools are installed
INFO AppiumDoctor ### Diagnostic completed, no fixes required. ###
```

### Example 6.4 — Common setup failures and fixes

| Error | Likely cause | Fix |
|---|---|---|
| `ANDROID_HOME is not set` | SDK path missing from env | Set `ANDROID_HOME` to the SDK directory[reference:24] |
| `JAVA_HOME is not set` | JDK path missing | Set `JAVA_HOME` to the JDK home (not `bin`)[reference:25] |
| `adb: command not found` | Platform-tools not on `PATH` | Add `$ANDROID_HOME/platform-tools` to `PATH` |
| `appium: command not found` | npm global bin not on `PATH` | Add npm's global bin to `PATH` |
| `No driver found for automationName` | Driver not installed | `appium driver install uiautomator2` |

---

## 7. Android Studio Setup

**Definition:** Android Studio is the official Android IDE and the easiest way to install the **Android SDK**, **platform-tools**, **build-tools**, and the **Android Emulator** — all of which Appium's UiAutomator2 driver depends on. After installation, you must set **`ANDROID_HOME`** and **`JAVA_HOME`** environment variables so Appium can locate the SDK and JDK[reference:26][reference:27].

### Example 7.1 — Required SDK components

Open **Android Studio → Settings → Languages & Frameworks → Android SDK** and ensure these are installed[reference:28]:

| Component | Purpose |
|---|---|
| **Android SDK Platform** (API 30+) | The Android version you automate |
| **Android SDK Platform-Tools** | Provides `adb` and device communication |
| **Android SDK Build-Tools** | Required by UiAutomator2 for building helpers |
| **Android Emulator** | Runs AVDs for testing |
| **System images** | Per API level, for each AVD |

### Example 7.2 — Set environment variables (macOS / Linux)

```bash
# ~/.zshrc or ~/.bashrc
export ANDROID_HOME="$HOME/Library/Android/sdk"
export JAVA_HOME="$(/usr/libexec/java_home -v 17)"   # macOS
# Linux example: export JAVA_HOME="/usr/lib/jvm/java-17-openjdk-amd64"

export PATH="$ANDROID_HOME/platform-tools:$PATH"
export PATH="$ANDROID_HOME/emulator:$PATH"
export PATH="$ANDROID_HOME/cmdline-tools/latest/bin:$PATH"
```

### Example 7.3 — Set environment variables (Windows)

```powershell
# PowerShell (set for current user)
[Environment]::SetEnvironmentVariable("ANDROID_HOME", "$env:LOCALAPPDATA\Android\Sdk", "User")
[Environment]::SetEnvironmentVariable("JAVA_HOME", "C:\Program Files\Eclipse Adoptium\jdk-17", "User")

# Add platform-tools to PATH
$oldPath = [Environment]::GetEnvironmentVariable("Path", "User")
[Environment]::SetEnvironmentVariable("Path", "$oldPath;$env:LOCALAPPDATA\Android\Sdk\platform-tools", "User")
```

### Example 7.4 — Verify the Android toolchain

```bash
# Verify SDK and tools
echo $ANDROID_HOME
echo $JAVA_HOME
adb version
sdkmanager --list_installed
avdmanager list avd
```

### Example 7.5 — What each tool is for

| Tool | Location | Purpose |
|---|---|---|
| **`adb`** | `$ANDROID_HOME/platform-tools/adb` | Device communication, install, shell |
| **`sdkmanager`** | `$ANDROID_HOME/cmdline-tools/latest/bin/` | Install/update SDK packages |
| **`avdmanager`** | `$ANDROID_HOME/cmdline-tools/latest/bin/` | Create/manage emulators |
| **`emulator`** | `$ANDROID_HOME/emulator/emulator` | Launch AVDs from the command line |

---

## 8. Android Emulator Setup

**Definition:** An **Android Virtual Device (AVD)** is a software emulator that runs a full Android OS image on your computer. Appium's UiAutomator2 driver can **automatically launch** an AVD when you specify the `appium:avd` capability, or you can start it manually via Android Studio or the `emulator` command[reference:29][reference:30].

### Example 8.1 — Create an AVD (Android Studio)

```
1. Open Android Studio → Device Manager → "Create Device"
2. Choose a hardware profile (e.g., Pixel 7)
3. Choose a system image (e.g., API 34, Google APIs)
4. Name the AVD (e.g., "Pixel_7_API_34")
5. Finish → the AVD appears in the Device Manager
```

### Example 8.2 — Create an AVD from the command line

```bash
# List available system images
sdkmanager --list | grep "system-images"

# Install a system image (example: API 34, Google APIs, x86_64)
sdkmanager "system-images;android-34;google_apis;x86_64"

# Create the AVD
avdmanager create avd \
  -n Pixel_7_API_34 \
  -k "system-images;android-34;google_apis;x86_64" \
  -d pixel_7

# List AVDs
avdmanager list avd
```

### Example 8.3 — Launch the emulator

```bash
# From the command line
emulator -avd Pixel_7_API_34

# With cold boot (clean state)
emulator -avd Pixel_7_API_34 -no-snapshot-load

# Verify it is connected
adb devices
# Expected:
# List of devices attached
# emulator-5554   device
```

### Example 8.4 — Let Appium launch the AVD automatically

**Definition:** If the specified AVD is not running when a session starts, the UiAutomator2 driver will **automatically launch it**[reference:31].

```javascript
// Capabilities that let Appium start the emulator
const capabilities = {
  platformName: 'Android',
  'appium:automationName': 'UiAutomator2',
  'appium:avd': 'Pixel_7_API_34',        // AVD name from `avdmanager list avd`
  'appium:app': '/path/to/app.apk',
  'appium:avdLaunchTimeout': 120000,      // optional: give the emulator time to boot
};
```

### Example 8.5 — Emulator vs. real device

| Aspect | Emulator (AVD) | Real device |
|---|---|---|
| **Speed** | Fast to create, slower to boot | No boot time |
| **Hardware sensors** | Simulated (camera, GPS, sensors) | Real sensors |
| **Performance** | Depends on host CPU | True device performance |
| **Cost** | Free | Device cost |
| **Best for** | Fast feedback, CI, UI logic | Release validation, hardware features |

### Example 8.6 — Useful emulator flags for testing

| Flag | Effect |
|---|---|
| `-no-snapshot-load` | Cold boot (clean state every run) |
| `-no-audio` | Disable audio (faster CI) |
| `-no-window` | Headless (CI servers) |
| `-gpu swiftshader_indirect` | Software GPU (headless CI) |
| `-writable-system` | Allow `adb remount` for system changes |

---

## 9. ADB Commands

**Definition:** **Android Debug Bridge (ADB)** is the command-line tool that lets you communicate with an Android device or emulator — install apps, run shell commands, capture screenshots, read logs, and manage the device. It lives at `$ANDROID_HOME/platform-tools/adb` and is essential for Appium setup and debugging[reference:32].

### Example 9.1 — Device discovery and state

```bash
# List connected devices
adb devices
# List with model and product info
adb devices -l

# Get the device's serial (UDID) — required for parallel testing[reference:33]
adb get-serialno

# Restart the ADB server if devices are not detected
adb kill-server
adb start-server
```

### Example 9.2 — Install, uninstall, and manage apps

```bash
# Install an APK
adb install /path/to/app.apk

# Reinstall, preserving data
adb install -r /path/to/app.apk

# Uninstall an app
adb uninstall com.example.app

# List installed packages (filtered)
adb shell pm list packages | grep example
```

### Example 9.3 — Interact with the device

```bash
# Open a shell on the device
adb shell

# Tap at coordinates (x y)
adb shell input tap 540 1200

# Swipe from (x1,y1) to (x2,y2) in duration ms
adb shell input swipe 540 1800 540 400 300

# Type text
adb shell input text "hello%sworld"   # %s = space

# Press a hardware key (KEYCODE_BACK = 4)
adb shell input keyevent 4
```

### Example 9.4 — Capture UI hierarchy and screenshots

```bash
# Dump the current UI hierarchy to the device
adb shell uiautomator dump /sdcard/ui.xml

# Pull the XML to your machine
adb pull /sdcard/ui.xml

# Take a screenshot
adb exec-out screencap -p > screen.png
```

> **Tip:** `adb shell uiautomator dump` is the manual alternative to Appium Inspector when you need the raw XML page source[reference:34].

### Example 9.5 — Logs and debugging

```bash
# Stream the full logcat
adb logcat

# Filter by tag and priority (E = Error)
adb logcat -s "MyAppTag:E"

# Clear the log buffer
adb logcat -c
```

### Example 9.6 — File transfer and port forwarding

```bash
# Push a file to the device
adb push local.txt /sdcard/Download/

# Pull a file from the device
adb pull /sdcard/Download/remote.txt .

# Forward a device port to the host (e.g., for a local server)
adb forward tcp:8080 tcp:8080
```

### Example 9.7 — ADB command cheat sheet

| Task | Command |
|---|---|
| List devices | `adb devices -l` |
| Get serial/UDID | `adb get-serialno` |
| Install APK | `adb install app.apk` |
| Uninstall app | `adb uninstall com.example.app` |
| Tap | `adb shell input tap 540 1200` |
| Swipe | `adb shell input swipe 540 1800 540 400 300` |
| Type text | `adb shell input text "hello"` |
| Press back | `adb shell input keyevent 4` |
| Dump UI XML | `adb shell uiautomator dump /sdcard/ui.xml` |
| Screenshot | `adb exec-out screencap -p > screen.png` |
| Logcat | `adb logcat -s "TAG:E"` |
| Restart ADB | `adb kill-server && adb start-server` |

---

## 10. UiAutomator2 Driver

**Definition:** **UiAutomator2** is Appium's primary driver for **Android automation**. It is built on Google's UiAutomator2 framework and supports native Android apps, hybrid apps, and mobile web. It replaces the older UiAutomator driver and is the default choice for Android testing with Appium[reference:35][reference:36].

### Example 10.1 — Install and verify UiAutomator2

```bash
# Install the driver
appium driver install uiautomator2

# Verify the environment
appium driver doctor uiautomator2

# List installed drivers
appium driver list
```

### Example 10.2 — Core UiAutomator2 capabilities

| Capability | Type | Required? | Description |
|---|---|---|---|
| **`platformName`** | `"Android"` | Yes | Must be `Android`[reference:37] |
| **`appium:automationName`** | `"UiAutomator2"` | Yes | Selects the driver (case-insensitive)[reference:38] |
| **`appium:deviceName`** | string | Recommended | Human-readable device name (not used for selection)[reference:39] |
| **`appium:udid`** | string | Recommended | Device serial from `adb devices -l`[reference:40] |
| **`appium:avd`** | string | For emulators | AVD name; driver auto-launches it if not running[reference:41] |
| **`appium:app`** | string | Optional | Absolute path or URL to the APK |
| **`appium:appPackage`** | string | Optional | App package to launch (instead of `app`) |
| **`appium:appActivity`** | string | Optional | Activity to launch |
| **`appium:platformVersion`** | string | Optional | Android version (used if `udid`/`avd` not set)[reference:42] |
| **`appium:noReset`** | boolean | Optional | Do not reset app state between sessions |
| **`appium:fullReset`** | boolean | Optional | Uninstall and reinstall the app |
| **`appium:skipDeviceInitialization`** | boolean | Optional | Skip device setup (faster for already-configured sessions)[reference:43] |
| **`appium:systemPort`** | integer | For parallel tests | Unique port per session |
| **`appium:chromedriverExecutable`** | string | For hybrid/web | Path to ChromeDriver for WebView testing |

### Example 10.3 — Minimal UiAutomator2 session

```javascript
// ui2-session.js — minimal Android session
const capabilities = {
  platformName: 'Android',
  'appium:automationName': 'UiAutomator2',
  'appium:deviceName': 'Pixel_7_API_34',
  'appium:udid': 'emulator-5554',          // from `adb devices -l`
  'appium:app': '/path/to/app.apk',
  'appium:noReset': false,
};
```

### Example 10.4 — Launch an installed app by package + activity

```javascript
// Instead of installing an APK, launch an already-installed app
const capabilities = {
  platformName: 'Android',
  'appium:automationName': 'UiAutomator2',
  'appium:deviceName': 'Pixel_7_API_34',
  'appium:appPackage': 'com.example.app',
  'appium:appActivity': '.MainActivity',
};
```

### Example 10.5 — Parallel testing with unique `systemPort`

**Definition:** When running multiple UiAutomator2 sessions on the same machine, each session needs a **unique `systemPort`** so the UiAutomator2 server inside the app does not collide[reference:44].

```javascript
// Parallel sessions — assign a unique systemPort per worker
const capabilities = {
  platformName: 'Android',
  'appium:automationName': 'UiAutomator2',
  'appium:udid': deviceSerial,             // unique per device
  'appium:systemPort': 8200 + workerId,    // unique per session
  'appium:app': '/path/to/app.apk',
};
```

### Example 10.6 — UiAutomator2-specific settings

| Setting | Type | Effect |
|---|---|---|
| `waitForSelectorTimeout` | integer (ms) | How long to wait for an element to appear[reference:45] |
| `waitForIdleTimeout` | integer (ms) | How long to wait for the UI to become idle |
| `allowInvisibleElements` | boolean | Include non-visible elements in the page source[reference:46] |
| `includeA11yActionsInPageSource` | boolean | Include accessibility actions in the XML source[reference:47] |
| `mjpegServerFramerate` | integer (1–60) | Screenshot streaming frame rate[reference:48] |

---

## 11. XCUITest Driver Basics

**Definition:** The **XCUITest driver** is Appium's driver for **iOS automation**. It uses Apple's **XCTest** framework and **WebDriverAgent (WDA)** — a WebDriver server that runs on the iOS device — to execute commands. The driver builds and installs WDA via `xcodebuild`, then proxies WebDriver commands to it[reference:49][reference:50].

> **Important:** iOS automation with XCUITest requires **macOS** and **Xcode**. There is no way to run XCUITest sessions on Linux or Windows[reference:51].

### Example 11.1 — XCUITest session flow

```
Test script → Appium Server → XCUITest Driver → WebDriverAgent (on device) → XCTest → App
```

1. The driver runs `xcodebuild` to build and install **WebDriverAgentRunner** on the device.
2. WDA starts an HTTP server on the device.
3. The driver forwards WebDriver commands to WDA.
4. WDA executes them through Apple's XCTest framework[reference:52].

### Example 11.2 — Core XCUITest capabilities

| Capability | Type | Required? | Description |
|---|---|---|---|
| **`platformName`** | `"iOS"` | Yes | Must be `iOS` |
| **`appium:automationName`** | `"XCUITest"` | Yes | Selects the XCUITest driver |
| **`appium:deviceName`** | string | Recommended | Device name (e.g., `iPhone 15`) |
| **`appium:udid`** | string | For real devices | Device UDID（from Xcode or `idevice_id -l`）[reference:53] |
| **`appium:xcodeOrgId`** | string | For real devices | Apple Developer Team ID for signing[reference:54] |
| **`appium:xcodeSigningId`** | string | For real devices | Signing identity (e.g., `iPhone Developer`) |
| **`appium:platformVersion`** | string | Optional | iOS version (e.g., `17.0`) |
| **`appium:app`** | string | Optional | Path to `.app` or `.ipa` file |
| **`appium:bundleId`** | string | Optional | Bundle ID to launch an installed app |
| **`appium:wdaLocalPort`** | integer | For parallel tests | Unique WDA port per session[reference:55] |
| **`appium:usePrebuiltWDA`** | boolean | Optional | Skip `xcodebuild` and use a prebuilt WDA[reference:56] |
| **`appium:prebuiltWDAPath`** | string | Optional | Path to a prebuilt WDA `.xctestrun` file[reference:57] |

### Example 11.3 — Minimal XCUITest session (simulator)

```javascript
// xcuitest-simulator.js — iOS Simulator session
const capabilities = {
  platformName: 'iOS',
  'appium:automationName': 'XCUITest',
  'appium:deviceName': 'iPhone 15',
  'appium:platformVersion': '17.0',
  'appium:app': '/path/to/MyApp.app',
};
```

### Example 11.4 — Real device session (signing required)

```javascript
// xcuitest-real-device.js — real iPhone session
const capabilities = {
  platformName: 'iOS',
  'appium:automationName': 'XCUITest',
  'appium:deviceName': 'iPhone 15 Pro',
  'appium:udid': '00008110-001A2B3C4D5E6F7G',   // from Xcode
  'appium:xcodeOrgId': 'ABCDE12345',             // Apple Team ID
  'appium:xcodeSigningId': 'iPhone Developer',
  'appium:app': '/path/to/MyApp.ipa',
};
```

> **Note:** Real-device iOS testing fails most often **before the app launches** — due to device trust, wrong UDID, missing Xcode signing, or WDA build failure. Verify these first[reference:58].

### Example 11.5 — Prebuilt WDA (faster session startup)

**Definition:** By default, the XCUITest driver runs `xcodebuild` **every time** a new session starts, which is slow. You can build WDA once and reuse it via `appium:usePrebuiltWDA` or `appium:prebuiltWDAPath`[reference:59].

```javascript
// Reuse a prebuilt WDA to skip xcodebuild on each session
const capabilities = {
  platformName: 'iOS',
  'appium:automationName': 'XCUITest',
  'appium:deviceName': 'iPhone 15',
  'appium:usePrebuiltWDA': true,
  'appium:prebuiltWDAPath': '/path/to/WebDriverAgentRunner.xctestrun',
  'appium:app': '/path/to/MyApp.app',
};
```

### Example 11.6 — Parallel iOS testing with unique WDA ports

```javascript
// Parallel iOS sessions — each needs a unique wdaLocalPort
const capabilities = {
  platformName: 'iOS',
  'appium:automationName': 'XCUITest',
  'appium:udid': deviceUdid,
  'appium:wdaLocalPort': 8100 + workerId,    // unique per session[reference:60]
  'appium:app': '/path/to/MyApp.app',
};
```

### Example 11.7 — XCUITest prerequisites checklist

```
□ macOS machine (Xcode required)
□ Xcode installed and command-line tools selected (`xcode-select -p`)
□ iOS device trusted on the Mac (or a Simulator available)
□ Apple Developer account / Team ID (for real devices)
□ XCUITest driver installed: `appium driver install xcuitest`
□ Device UDID known (real devices)
□ Xcode signing configured for WebDriverAgent
□ Simulator or real device visible in Xcode Devices window
```

---

# Appendices

## A. Capability Cheat Sheet

| Capability | Android (UiAutomator2) | iOS (XCUITest) |
|---|---|---|
| `platformName` | `Android` | `iOS` |
| `appium:automationName` | `UiAutomator2` | `XCUITest` |
| `appium:deviceName` | e.g. `Pixel_7_API_34` | e.g. `iPhone 15` |
| `appium:udid` | `adb devices -l` | Xcode / `idevice_id -l` |
| `appium:avd` | AVD name (emulator) | — |
| `appium:platformVersion` | e.g. `14` | e.g. `17.0` |
| `appium:app` | `.apk` path | `.app` / `.ipa` path |
| `appium:appPackage` | `com.example.app` | — |
| `appium:appActivity` | `.MainActivity` | — |
| `appium:bundleId` | — | `com.example.app` |
| `appium:noReset` | boolean | boolean |
| `appium:fullReset` | boolean | boolean |
| `appium:systemPort` | Unique per parallel session | — |
| `appium:wdaLocalPort` | — | Unique per parallel session |
| `appium:xcodeOrgId` | — | Apple Team ID |
| `appium:usePrebuiltWDA` | — | boolean |

## B. ADB Command Cheat Sheet

```bash
# Devices
adb devices -l
adb get-serialno
adb kill-server && adb start-server

# Apps
adb install app.apk
adb install -r app.apk
adb uninstall com.example.app
adb shell pm list packages | grep example

# Input
adb shell input tap 540 1200
adb shell input swipe 540 1800 540 400 300
adb shell input text "hello"
adb shell input keyevent 4        # BACK

# UI / screenshots
adb shell uiautomator dump /sdcard/ui.xml
adb pull /sdcard/ui.xml
adb exec-out screencap -p > screen.png

# Logs
adb logcat -s "MyTag:E"
adb logcat -c

# Files
adb push local.txt /sdcard/Download/
adb pull /sdcard/Download/remote.txt .
adb forward tcp:8080 tcp:8080
```

## C. TL;DR

- **Appium** is a cross-platform UI automation framework built on **W3C WebDriver**; it uses **drivers** to automate each platform under one unified API.
- **Architecture** = **Client → Appium Server → Platform Driver → Device**; Appium 2+ uses **W3C WebDriver only** (no JSONWP), serves at the **root path** (no `/wd/hub`), and requires the `appium:` prefix for non-standard capabilities.
- **Appium Server** = Node.js HTTP server; install drivers separately (`appium driver install uiautomator2`), start with `appium`, verify with `appium driver doctor`.
- **Appium Inspector** = GUI for inspecting the UI hierarchy and recording code; **requires a running Appium server**.
- **Appium Clients** = language-specific libraries (Java, Python, JS/WebdriverIO, Ruby, .NET); they send WebDriver commands to the server.
- **Appium Setup** = install Appium + drivers + Node.js + JDK + Android SDK (and Xcode for iOS); verify with `appium driver doctor`.
- **Android Studio Setup** = install SDK, platform-tools, build-tools, emulator; set `ANDROID_HOME` and `JAVA_HOME`.
- **Android Emulator Setup** = create an AVD (`avdmanager create avd`), launch it (`emulator -avd`), or let Appium auto-launch it via `appium:avd`.
- **ADB Commands** = `adb devices`, `adb install`, `adb shell input`, `adb shell uiautomator dump`, `adb logcat`, `adb exec-out screencap`.
- **UiAutomator2 Driver** = primary Android driver; requires `ANDROID_HOME`, JDK, and SDK tools; use `appium:systemPort` for parallel tests.
- **XCUITest Driver** = iOS driver; requires **macOS + Xcode**; uses **WebDriverAgent**; real devices need `appium:udid`, `appium:xcodeOrgId`, and signing.
