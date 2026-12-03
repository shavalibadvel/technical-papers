# Selenium Waiting Strategies


Perhaps the most common challenge for browser automation is ensuring that the web application is in a state to execute a particular Selenium command as desired. The processes often end up in a race condition where sometimes the browser gets into the right state first (things work as intended) and sometimes the Selenium code executes first (things do not work as intended). This is one of the primary causes of flaky tests.

All navigation commands wait for a specific readyState value based on the page load strategy (the default value to wait for is "complete") before the driver returns control to the code. The readyState only concerns itself with loading assets defined in the HTML, but loaded JavaScript assets often result in changes to the site, and elements that need to be interacted with may not yet be on the page when the code is ready to execute the next Selenium command.

The first solution many people turn to is adding a sleep statement to pause the code execution for a set period of time. Because the code can’t know exactly how long it needs to wait, this can fail when it doesn’t sleep long enough. Alternately, if the value is set too high and a sleep statement is added in every place it is needed, the duration of the session can become prohibitive.

Selenium provides two different mechanisms for synchronization that are better.

## Implicit waits
Selenium has a built-in way to automatically wait for elements called an implicit wait. An implicit wait value can be set either with the timeouts capability in the browser options, or with a driver method .

This is a global setting that applies to every element location call for the entire session. The default value is 0, which means that if the element is not found, it will immediately return an error. If an implicit wait is set, the driver will wait for the duration of the provided value before returning the error. Note that as soon as the element is located, the driver will return the element reference and the code will continue executing, so a larger implicit wait value won’t necessarily increase the duration of the session.

**Example:**
> driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(2));


## Explicit waits
Explicit waits are loops added to the code that poll the application for a specific condition to evaluate as true before it exits the loop and continues to the next command in the code. If the condition is not met before a designated timeout value, the code will give a timeout error. Since there are many ways for the application not to be in the desired state, explicit waits are a great choice to specify the exact condition to wait for in each place it is needed. Another nice feature is that, by default, the Selenium Wait class automatically waits for the designated element to exist.

Most bindings include a set of ready-made conditions for the situations that come up most often in waits. You don’t have to write a custom lambda for each one. Conditions that take a locator search for the element on every poll, so they also wait for it to appear. Many of them hand back the element (or elements) once the condition is met, letting you use the result of the wait directly.

**Example:**
> Wait<WebDriver> wait = new WebDriverWait(driver, Duration.ofSeconds(2));
> wait.until(ExpectedConditions.titleIs("Web form - target page"));
> WebElement message = wait.until(ExpectedConditions.presenceOfElementLocated(By.id("message")));
> wait.until(ExpectedConditions.visibilityOf(message));
> wait.until(ExpectedConditions.textToBePresentInElement(message, "Received!"));

