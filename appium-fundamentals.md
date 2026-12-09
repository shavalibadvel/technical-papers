# Mobile Testing Fundamentals 

## 1. Introduction to Mobile Testing

**Definition:** Mobile testing is the process of verifying that a mobile application — native, hybrid, or mobile web — functions correctly, performs acceptably, is secure, and provides a usable experience across the enormous variety of **devices, screen sizes, OS versions, networks, and user conditions**. Unlike web testing, mobile testing must account for hardware sensors, battery, interruptions (calls, notifications), network switching, and app-store distribution rules.

### Example  — The mobile testing landscape (what makes it different)

| Dimension | Web Testing | Mobile Testing |
|---|---|---|
| **Devices** | A few browsers | Thousands of device models |
| **OS versions** | Browser versions | OS fragmentation (Android especially) |
| **Network** | Mostly stable | 2G/3G/4G/5G, Wi-Fi, airplane mode, switching |
| **Interruptions** | Rare | Calls, SMS, notifications, low battery, alarms |
| **Sensors** | None | GPS, accelerometer, gyroscope, camera, biometrics |
| **Distribution** | Instant deploy | App-store review (iOS days, Android hours) |
| **Install/update** | Not applicable | Install, upgrade, downgrade, uninstall flows |
| **Permissions** | Browser prompts | Runtime OS permissions (camera, location, etc.) |

### Example  — The mobile test pyramid

**Definition of the pyramid:** The same layered strategy as web testing, adapted for mobile — many fast unit tests, fewer integration/widget tests, fewest (but most valuable) end-to-end UI tests.

```
        ▲    E2E / UI Tests (Appium, Espresso, XCUITest)   — few, slow, brittle
       ▲▲▲   Integration / Widget Tests (Espresso, XCTest) — medium
      ▲▲▲▲▲  Unit Tests (JUnit, XCTest, Jest)              — many, fast, cheap
```

### Example  — Core mobile test types 

**a) Functional testing** — *Definition:* Verifies features work as specified.
*Example scenario:* "Login with valid credentials navigates to the home screen."

**b) Usability testing** — *Definition:* Verifies the app is intuitive and accessible.
*Example scenario:* "All buttons are ≥ 44×44 pt (iOS) / 48×48 dp (Android) tap targets."

**c) Compatibility testing** — *Definition:* Verifies the app works across device/OS combinations.
*Example scenario:* "Onboarding flow completes on Android 8.0, 12, and 15 on small, medium, and large screens."

**d) Performance testing** — *Definition:* Verifies responsiveness, resource use, and stability under load.
*Example scenario:* "Cold start < 2s; app memory stays below 200 MB during a 10-minute session."

**e) Security testing** — *Definition:* Verifies data protection, auth, and resistance to tampering.
*Example scenario:* "Credentials are stored in Keychain/Keystore, not plain SharedPreferences/UserDefaults."

**f) Localization testing** — *Definition:* Verifies language, currency, date, and RTL layout support.
*Example scenario:* "Arabic locale renders right-to-left; German text does not overflow buttons."

**g) Interruption testing** — *Definition:* Verifies the app recovers gracefully from external interruptions.
*Example scenario:* "Incoming call during checkout returns the user to the same cart state."

**h) Network condition testing** — *Definition:* Verifies behavior under poor or changing connectivity.
*Example scenario:* "Switching from Wi-Fi to 3G mid-upload resumes without data loss."

**i) Installation & update testing** — *Definition:* Verifies install, upgrade, and migration paths.
*Example scenario:* "Upgrading from v2.1 to v3.0 preserves the user's local drafts."

### Example 1.4 — Sample end-to-end test case

```
Test Case: TC-LOGIN-001
Title:       Successful login with valid credentials
Preconditions: App installed; test account exists; network available
Steps:
  1. Launch the app.
  2. Tap "Log In".
  3. Enter valid email and password.
  4. Tap "Submit".
Expected:
  - Home screen appears within 2 seconds.
  - User's display name is shown in the header.
  - Auth token is stored securely (not in plain text).
Postconditions: User session persists after app restart.
```

---

## 2. Native Applications

**Definition:** A native app is built specifically for one platform using that platform's official language and SDK — **Swift/Objective-C + Xcode** for iOS, **Kotlin/Java + Android Studio** for Android. Native apps compile to platform machine code, have direct access to every device API (camera, GPS, biometrics, Bluetooth, sensors), deliver the best performance, and are distributed through the App Store and Google Play. The trade-off is that **each platform requires its own separate codebase and test suite**.

### Example 2.1 — Characteristics of native apps

| Characteristic | Native app behavior |
|---|---|
| **Language** | Swift/Obj-C (iOS), Kotlin/Java (Android) |
| **UI** | Real platform components (UIKit/SwiftUI, Jetpack Compose/Views) |
| **Performance** | Best — compiled, GPU-accelerated |
| **Device API access** | Full and immediate |
| **Offline support** | Excellent (local storage, SQLite, Core Data) |
| **Distribution** | App Store / Google Play review |
| **Code sharing** | None — separate codebase per platform |
| **Automation** | Best — full access to native accessibility trees |

### Example 2.2 — Android native UI test (Espresso)

**Definition of Espresso:** Google's native Android UI testing framework that runs in the same process as the app, synchronizing with the UI thread to eliminate flakiness.

```kotlin
// LoginTest.kt — Android native (Espresso)
@RunWith(AndroidJUnit4::class)
class LoginTest {

    @Rule
    @JvmField
    val activityRule = ActivityScenarioRule(LoginActivity::class.java)

    @Test
    fun validCredentials_navigatesToHome() {
        onView(withId(R.id.emailInput))
            .perform(typeText("qa@example.com"), closeSoftKeyboard())

        onView(withId(R.id.passwordInput))
            .perform(typeText("Str0ng!Pass"), closeSoftKeyboard())

        onView(withId(R.id.submitButton))
            .perform(click())

        onView(withId(R.id.homeHeader))
            .check(matches(isDisplayed()))
    }

    @Test
    fun invalidCredentials_showsError() {
        onView(withId(R.id.emailInput))
            .perform(typeText("bad@example.com"), closeSoftKeyboard())
        onView(withId(R.id.passwordInput))
            .perform(typeText("wrong"), closeSoftKeyboard())
        onView(withId(R.id.submitButton)).perform(click())

        onView(withText(R.string.invalid_credentials))
            .check(matches(isDisplayed()))
    }
}
```

### Example 2.3 — iOS native UI test (XCUITest)

**Definition of XCUITest:** Apple's native UI testing framework built into Xcode that drives the app through the accessibility layer.

```swift
// LoginUITests.swift — iOS native (XCUITest)
import XCTest

final class LoginUITests: XCTestCase {

    func testValidCredentialsNavigatesToHome() {
        let app = XCUIApplication()
        app.launch()

        app.textFields["emailInput"].tap()
        app.textFields["emailInput"].typeText("qa@example.com")

        app.secureTextFields["passwordInput"].tap()
        app.secureTextFields["passwordInput"].typeText("Str0ng!Pass")

        app.buttons["submitButton"].tap()

        XCTAssertTrue(app.staticTexts["homeHeader"].waitForExistence(timeout: 2))
    }

    func testInvalidCredentialsShowsError() {
        let app = XCUIApplication()
        app.launch()

        app.textFields["emailInput"].tap()
        app.textFields["emailInput"].typeText("bad@example.com")

        app.secureTextFields["passwordInput"].tap()
        app.secureTextFields["passwordInput"].typeText("wrong")

        app.buttons["submitButton"].tap()

        XCTAssertTrue(app.staticTexts["Invalid credentials"].exists)
    }
}
```

### Example 2.4 — Native app testing checklist

```
□ Functional flows on the latest OS + two older major versions
□ Permission flows (grant, deny, "don't ask again")
□ Interruptions: call, SMS, notification, low battery, alarm
□ Background/foreground state restoration
□ Device rotation and split-screen (Android) / iPad multitasking
□ Accessibility: screen reader, dynamic type, contrast, tap targets
□ Secure storage (Keychain / Keystore) — no plain-text secrets
□ Battery and memory profile during a 10-minute session
□ Cold-start and warm-start timing
□ Install → upgrade (preserve data) → uninstall → reinstall
□ Deep links open the correct screen
□ Offline mode and sync-on-reconnect
```

### Example 2.5 — Native app automation with Appium (cross-platform)

**Definition of Appium:** An open-source, cross-platform automation framework that drives native, hybrid, and mobile web apps using the WebDriver protocol — one test suite can target both Android and iOS.

```javascript
// login.test.js — Appium (Node.js/WebdriverIO), works for both platforms
const { remote } = require('webdriverio');

(async () => {
  const driver = await remote({
    hostname: '127.0.0.1',
    port: 4723,
    capabilities: {
      platformName: 'Android',
      'appium:deviceName': 'Pixel_7_API_34',
      'appium:app': './apps/app-release.apk',
      'appium:automationName': 'UiAutomator2'
    }
  });

  await (await driver.$('id=com.example.app:id/emailInput')).setValue('qa@example.com');
  await (await driver.$('id=com.example.app:id/passwordInput')).setValue('Str0ng!Pass');
  await (await driver.$('id=com.example.app:id/submitButton')).click();

  const header = await driver.$('id=com.example.app:id/homeHeader');
  await header.waitForDisplayed({ timeout: 5000 });

  await driver.deleteSession();
})();
```

---

## 3. Hybrid Applications

**Definition:** A hybrid app is a **native shell (WebView container) that hosts web content** built with HTML, CSS, and JavaScript. Frameworks like **Apache Cordova / PhoneGap, Ionic, Capacitor, React Native, and Flutter** bridge web or cross-platform code to native device APIs. Hybrid apps let one codebase ship to both platforms and can be updated without app-store review if content is loaded remotely — but they may have weaker performance than native, depend on the WebView, and require testing both the native shell **and** the web content.

> **Note:** React Native and Flutter technically render with native components rather than a WebView, but they are commonly grouped under "hybrid/cross-platform" because they share one codebase across platforms. This guide follows that convention.

### Example 3.1 — Hybrid app architecture (what to test)

```
┌──────────────────────────────────────────────┐
│  NATIVE SHELL (Swift/Kotlin)                 │
│  ├─ Splash screen, permissions, push, deep   │
│  │  links, biometrics, secure storage        │
│  └─ WebView / Native renderer                │
│       └─ WEB/JS CONTENT (HTML/CSS/JS or      │
│          React/Flutter widget tree)          │
│            └─ API calls (fetch/axios/http)   │
└──────────────────────────────────────────────┘

Test BOTH layers:
  • Native shell  → permissions, push, deep links, lifecycle
  • Web content   → UI flows, rendering, API integration, offline
  • The bridge    → JS↔native API calls, callbacks, error handling
```

### Example 3.2 — Hybrid app test types (definition + example)

**a) Native shell testing** — *Definition:* Verifies the wrapper (permissions, push, deep links, lifecycle).
*Example:* "Denying camera permission shows a fallback screen inside the WebView."

**b) WebView content testing** — *Definition:* Verifies the HTML/JS UI inside the WebView.
*Example:* "Product grid renders and scrolls correctly inside the WebView on a small screen."

**c) Bridge testing** — *Definition:* Verifies JavaScript ↔ native communication (Cordova plugins, Capacitor APIs, React Native native modules).
*Example:* "Tapping 'Take Photo' in the web layer invokes the native camera plugin and returns the image."

**d) Offline & cache testing** — *Definition:* Verifies cached content and sync behavior.
*Example:* "Previously viewed articles remain readable offline; changes sync on reconnect."

**e) Update testing** — *Definition:* Verifies over-the-air (OTA) content updates and app-store version updates.
*Example:* "A remote content bundle update applies on next launch without breaking navigation."

### Example 3.3 — Hybrid app automation with Appium (WebView context switch)

**Definition of context switching:** In a hybrid app, Appium can switch between the **native context** and the **WebView context** so you can use Selenium locators on the web content.

```javascript
// hybrid.test.js — Appium + WebView context switch
const { remote } = require('webdriverio');

(async () => {
  const driver = await remote({
    hostname: '127.0.0.1',
    port: 4723,
    capabilities: {
      platformName: 'Android',
      'appium:deviceName': 'Pixel_7_API_34',
      'appium:app': './apps/hybrid-app.apk',
      'appium:automationName': 'UiAutomator2',
      'appium:chromedriverExecutable': '/path/to/chromedriver'
    }
  });

  // 1) Native context — dismiss permission dialog
  await (await driver.$('id=com.android.permissioncontroller:id/permission_allow_button')).click();

  // 2) Switch to WebView context
  const contexts = await driver.getContexts();
  console.log('Contexts:', contexts);                    // e.g. ['NATIVE_APP', 'WEBVIEW_com.example.app']
  const webview = contexts.find(c => c.startsWith('WEBVIEW'));
  await driver.switchContext(webview);

  // 3) Selenium-style locators now work on the web content
  await (await driver.$('input#email')).setValue('qa@example.com');
  await (await driver.$('input#password')).setValue('Str0ng!Pass');
  await (await driver.$('button#submit')).click();

  // 4) Assert on web content
  const header = await driver.$('h1.welcome');
  await header.waitForDisplayed({ timeout: 5000 });

  // 5) Switch back to native if needed
  await driver.switchContext('NATIVE_APP');

  await driver.deleteSession();
})();
```

### Example 3.4 — Hybrid app testing checklist

```
□ Native shell: permissions, push notifications, deep links, biometrics
□ WebView content: rendering, scrolling, layout on small/large screens
□ Bridge: every JS↔native plugin call (success, failure, cancel)
□ File upload / camera / GPS invoked from web content
□ Offline cache and sync-on-reconnect
□ OTA content updates (if used) and app-store version updates
□ Performance: WebView memory, scroll smoothness, cold start
□ Security: no secrets in JS bundles, HTTPS-only, CSP where applicable
□ Accessibility: screen reader traversal across native + web layers
```

---

## 4. Mobile Web Applications

**Definition:** A mobile web app is a **website accessed through a mobile browser** (Chrome, Safari, Firefox, Samsung Internet). It is built with standard web technologies (HTML, CSS, JavaScript) and requires **no installation** — users navigate to a URL. It works across every platform with one codebase and updates instantly, but has **limited access to device APIs**, depends on browser performance, and cannot use push notifications on iOS (except limited web push support in recent versions) or app-store distribution.

### Example 4.1 — Responsive web vs mobile web app vs PWA

**Definitions:**
- **Responsive web app** — one site that adapts its layout to any screen size.
- **Mobile web app** — a web app optimized specifically for mobile browsers (often a separate experience or a dedicated mobile URL).
- **PWA (Progressive Web App)** — a web app with a service worker, manifest, and installability, offering app-like behavior (offline, home-screen icon, push on supported platforms).

| Feature | Responsive web | Mobile web app | PWA |
|---|---|---|---|
| Install required | No | No | Optional |
| Offline support | Limited | Limited | Strong (service worker) |
| Push notifications | No | No | Yes (Android; limited iOS) |
| Device API access | Limited | Limited | Moderate |
| App-store distribution | No | No | No (installable via browser) |
| Update model | Instant | Instant | Instant |

### Example 4.2 — Mobile web test scenarios (definition + example)

**a) Responsive layout testing** — *Definition:* Verifies layout adapts across viewport sizes and orientations.
*Example:* "Checkout page is usable at 320×568 (iPhone SE), 390×844 (iPhone 14), and 412×915 (Pixel 7), portrait and landscape."

**b) Cross-browser testing** — *Definition:* Verifies behavior across mobile browsers and their versions.
*Example:* "Date picker works on Safari iOS 17, Chrome Android 15, Samsung Internet 23, and Firefox Android."

**c) Touch interaction testing** — *Definition:* Verifies tap, swipe, pinch, long-press, and scroll behavior.
*Example:* "Pinch-to-zoom on the product image works; horizontal swipe switches gallery images without scrolling the page."

**d) Network condition testing** — *Definition:* Verifies behavior on slow, flaky, or offline networks.
*Example:* "On throttled 3G, the page shows a skeleton loader and completes within 5s; offline shows a cached fallback."

**e) Performance testing** — *Definition:* Verifies load and interaction speed on mobile hardware and networks.
*Example:* "Largest Contentful Paint < 2.5s on a mid-range Android device over 4G; Total Blocking Time < 200ms."

**f) Form & keyboard testing** — *Definition:* Verifies input behavior with on-screen keyboards.
*Example:* "Numeric fields open the numeric keypad; the keyboard does not cover the submit button."

**g) Orientation testing** — *Definition:* Verifies portrait/landscape behavior.
*Example:* "Rotating mid-form preserves entered data and reflows the layout."

### Example 4.3 — Playwright mobile web test (device emulation)

**Definition of device emulation:** Playwright (and Chrome DevTools) can emulate a mobile device's viewport, user agent, touch support, and device scale factor — useful for fast CI coverage, though it does not replace real-device testing.

```javascript
// mobile-web.test.js — Playwright with iPhone 14 emulation
const { test, expect, devices } = require('@playwright/test');

test.use({ ...devices['iPhone 14'] });

test('checkout is usable on mobile viewport', async ({ page }) => {
  await page.goto('https://shop.example.com');

  // Tap the product (touch-enabled due to device emulation)
  await page.getByRole('button', { name: 'Add to cart' }).tap();

  // Open cart and proceed
  await page.getByRole('link', { name: 'Cart' }).tap();
  await expect(page.getByTestId('cart-count')).toHaveText('1');

  await page.getByRole('button', { name: 'Checkout' }).tap();
  await expect(page.getByRole('heading', { name: 'Checkout' })).toBeVisible();
});

test('layout does not overflow at 320px width', async ({ page }) => {
  await page.setViewportSize({ width: 320, height: 568 });
  await page.goto('https://shop.example.com');
  const overflow = await page.evaluate(() =>
    document.documentElement.scrollWidth > document.documentElement.clientWidth
  );
  expect(overflow).toBe(false);
});
```

### Example 4.4 — Mobile web testing checklist

```
□ Responsive layout at 320, 360, 390, 412, 768, 1024 px widths
□ Portrait and landscape orientations
□ Cross-browser: Safari iOS, Chrome Android, Samsung Internet, Firefox
□ Touch: tap targets ≥ 48×48 dp, swipe, pinch, long-press
□ On-screen keyboard: correct input types, no field occlusion
□ Network: 3G throttling, offline fallback, reconnect
□ Performance: LCP < 2.5s, CLS < 0.1, TBT < 200ms on mid-range devices
□ Forms: autofill, validation messages, numeric/email/date keypads
□ Sticky headers, bottom nav, safe-area insets (notch devices)
□ Accessibility: screen reader, focus order, contrast, font scaling
□ Deep links / share URLs resolve correctly
□ Cookies, storage, and session behavior across browser restarts
```

---

## 5. Android vs iOS Testing

**Definition:** Android and iOS differ in **hardware diversity, OS fragmentation, design guidelines, permission models, automation frameworks, and distribution rules** — so testing strategies must differ. Android requires broader device/OS coverage and deals with heavy fragmentation; iOS requires tighter OS-version targeting, stricter App Store review, and Xcode-based tooling. Cross-platform tools (Appium, Maestro) can cover both, but platform-specific tools (Espresso, XCUITest) give deeper and more reliable coverage.

### Example 5.1 — Platform comparison

| Dimension | Android | iOS |
|---|---|---|
| **Manufacturers** | Many (Samsung, Pixel, Xiaomi, etc.) | Apple only |
| **OS fragmentation** | High — many versions in use | Low — most users on latest 2–3 versions |
| **Devices to cover** | Broad matrix (low/mid/high end) | Narrow (iPhone SE → Pro Max, iPads) |
| **Language** | Kotlin / Java | Swift / Objective-C |
| **UI toolkit** | Jetpack Compose / Views | SwiftUI / UIKit |
| **Design system** | Material Design | Human Interface Guidelines |
| **Back navigation** | System back button + gesture | Swipe-back + nav bar; no system back button |
| **Permissions** | Runtime permissions; "Don't ask again" | Runtime prompts; Settings-only after denial |
| **Notifications** | Rich channels, easy | Strict, user must opt in |
| **Distribution** | Google Play (hours review) + sideloading | App Store (days review), no sideloading |
| **Native automation** | Espresso, UI Automator | XCUITest |
| **Emulator/simulator** | Android Emulator (AVD) | iOS Simulator (Xcode) |
| **Debug tooling** | Logcat, Layout Inspector, Profiler | Xcode Instruments, Console |

### Example 5.2 — Android-specific test scenarios

**Definition:** Tests targeting Android's unique behaviors — back button, fragmentation, permissions, and manufacturer customizations.

```javascript
// android-specific.test.js — Appium
// 1) System back button behavior
await driver.pressKeyCode(4);                       // KEYCODE_BACK
const homeVisible = await (await driver.$('id=homeHeader')).isDisplayed();
expect(homeVisible).toBe(true);

// 2) "Don't ask again" permission denial
await (await driver.$('id=requestLocationButton')).click();
await (await driver.$('id=com.android.permissioncontroller:id/permission_deny_and_dont_ask_again_button')).click();
// Re-trigger: app must show a fallback, not crash
await (await driver.$('id=requestLocationButton')).click();
expect(await (await driver.$('id=locationFallback')).isDisplayed()).toBe(true);

// 3) App in split-screen mode
await driver.setWindowRect(0, 0, 720, 640);         // simulate split-screen height
expect(await (await driver.$('id=checkoutButton')).isDisplayed()).toBe(true);
```

**Android checklist:**
```
□ Back button and back gesture on every screen
□ Home, Recent Apps, and app-switcher restoration
□ Runtime permissions: grant, deny, deny-and-don't-ask-again
□ Fragmentation: low-end (2GB RAM), mid-range, flagship devices
□ OS versions: current + 2 older major versions
□ Manufacturer skins: Samsung One UI, Xiaomi MIUI/HyperOS
□ Split-screen and foldable posture changes
□ Doze mode and background execution limits
□ APK size, install time, upgrade preserves data
□ Deep links (intent filters) and app links
```

### Example 5.3 — iOS-specific test scenarios

**Definition:** Tests targeting iOS's unique behaviors — swipe-back navigation, strict permissions, notification opt-in, and safe areas on notch devices.

```swift
// ios-specific.swift — XCUITest
func testSwipeBackReturnsToPreviousScreen() {
    let app = XCUIApplication()
    app.launch()

    app.buttons["products"].tap()
    XCTAssertTrue(app.staticTexts["Products"].waitForExistence(timeout: 2))

    // Interactive pop gesture
    let start = app.coordinate(withNormalizedOffset: CGVector(dx: 0.01, dy: 0.5))
    let end   = app.coordinate(withNormalizedOffset: CGVector(dx: 0.9, dy: 0.5))
    start.press(forDuration: 0.05, thenDragTo: end)

    XCTAssertTrue(app.staticTexts["Home"].waitForExistence(timeout: 2))
}

func testNotificationPermissionDeniedStillWorks() {
    let app = XCUIApplication()
    app.launchArguments += ["-UITestSkipNotifications"]  // test hook
    app.launch()

    // App must remain fully usable when notifications are denied
    XCTAssertTrue(app.buttons["browse"].exists)
}
```

**iOS checklist:**
```
□ Swipe-back and nav-bar back on every screen
□ Safe-area insets on notch/Dynamic Island devices
□ Permission prompts: allow, deny, and Settings-only changes
□ Notification opt-in / opt-out flows
□ Face ID / Touch ID and fallback to passcode
□ Background refresh and app suspension/restoration
□ Low Power Mode and thermal throttling behavior
□ iPad multitasking (Split View, Slide Over) — if iPad supported
□ Dark Mode and Dynamic Type (large text)
□ App Store review guidelines and privacy manifest requirements
```

### Example 5.4 — Cross-platform test matrix (sample)

**Definition:** A coverage plan that balances device breadth against the cost of maintaining real devices — a small, high-value matrix beats an exhaustive one.

| Platform | Device tier | Example device | OS | Why |
|---|---|---|---|---|
| Android | Low-end | 2 GB RAM budget phone | Oldest supported | Worst-case performance |
| Android | Mid-range | Pixel 7 / Samsung A-series | Current | Most common profile |
| Android | Flagship | Samsung S24 / Pixel 8 Pro | Latest | Newest features, foldables |
| iOS | Small | iPhone SE (3rd gen) | Oldest supported | Smallest screen, oldest chip |
| iOS | Standard | iPhone 14 / 15 | Current | Majority user profile |
| iOS | Large | iPhone 15 Pro Max | Latest | Dynamic Island, safe areas |
| iOS | Tablet | iPad (10th gen) | Latest | Split View, larger canvas |

### Example 5.5 — Shared vs platform-specific test strategy

**Definition:** Run the bulk of business-logic and API tests **once** (shared), and reserve platform-specific suites for behavior that genuinely differs.

```
SHARED (run once, cross-platform):
  • API / integration tests
  • Business-logic unit tests
  • End-to-end happy paths via Appium/Maestro

PLATFORM-SPECIFIC (run per platform):
  Android: back button, permissions, split-screen, fragmentation, skins
  iOS:     swipe-back, safe areas, notifications, biometrics, iPad multitasking

DEVICE-SPECIFIC (smoke only):
  Foldables, tablets, small-screen phones, notch/Dynamic Island devices
```

---

# Appendices

## A. Test Type Cheat Sheet

| Test type | What it verifies | Example check |
|---|---|---|
| **Functional** | Features work as specified | Login → Home screen |
| **Usability** | Intuitive, accessible | Tap targets ≥ 44/48 dp |
| **Compatibility** | Works across devices/OS | Onboarding on Android 8–15 |
| **Performance** | Speed, memory, stability | Cold start < 2s |
| **Security** | Data protection, auth | Secrets in Keychain/Keystore |
| **Localization** | Languages, RTL, formats | Arabic layout mirrors |
| **Interruption** | Recovers from calls/SMS | Call during checkout preserves cart |
| **Network** | Poor/changing connectivity | Wi-Fi→3G upload resumes |
| **Install/update** | Install, upgrade, migrate | v2.1→v3.0 keeps drafts |

## B. Automation Tool Cheat Sheet

| Tool | Platform | App type | Best for |
|---|---|---|---|
| **Espresso** | Android | Native | Fast, reliable in-process UI tests |
| **UI Automator** | Android | Native/cross-app | System UI, multi-app flows |
| **XCUITest** | iOS | Native | Native iOS UI tests |
| **Appium** | Both | Native/hybrid/web | One cross-platform suite |
| **Maestro** | Both | Native/hybrid | Simple, YAML-based E2E flows |
| **Detox** | Both | React Native | RN-specific E2E with sync |
| **Playwright** | Mobile web | Web | Fast CI browser emulation |
| **BrowserStack / Sauce Labs** | Both | All | Real-device cloud matrix |

## C. TL;DR

- **Mobile testing** must handle devices, OS fragmentation, networks, interruptions, sensors, permissions, and app-store rules — far beyond web testing.
- **Native apps** = best performance and full device access, but separate codebases per platform; test with **Espresso (Android)** and **XCUITest (iOS)**.
- **Hybrid apps** = native shell + web/JS content; test **both layers and the bridge**, and use Appium's **context switching** for WebView content.
- **Mobile web apps** = no install, instant updates, limited device access; test **responsive layouts, browsers, touch, keyboards, and performance** — Playwright device emulation is great for fast CI.
- **Android vs iOS** differ in fragmentation, navigation, permissions, notifications, tooling, and distribution — run a **shared core suite** plus **platform-specific suites**, and keep a **small high-value device matrix**.
