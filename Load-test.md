###Introduction

The following load test was conducted on the production environment on [avok.herokuapp.com](avok.herokuapp.com)

The related non-functional requirement this load test aims to check is the need to withstand ~30 requests per month. 

It was done in Selenium tests in a Java code, which can be seen in the end of this document. The recorded time includes selenium traversing the index page and request form page and submitting a filled form and receiving a response.

The test consists of 100 consecutive consultation requests being submitted.

###Graph

![Graph](https://cloud.githubusercontent.com/assets/5450973/20796037/ec0755f8-b7dc-11e6-87fb-10beb6cd0a06.png)

###Statistics

All parameters in **milliseconds**.

Average duration: 2231.86

Minimum duration: 1903

Maximum duration: 3508

Standard deviation: 324.4244638237

###Conclusion

It can be seen, that the application rather stably takes about 2 seconds for creating one request. Note that this includes 3 HTTP requests - index page, form page, form submit. All of the requests succeeded.

The related non-functional requirement mentioned the application needs to withstand ~30 requests per month. Considering this, the requirement is fulfilled, because this test made 100 requests and in a short time.

###Code

The code for the load test is the following.

> > import java.util.regex.Pattern;
> > import java.util.concurrent.TimeUnit;
> > import org.junit.*;
> > import static org.junit.Assert.*;
> > import static org.hamcrest.CoreMatchers.*;
> > import org.openqa.selenium.*;
> > import org.openqa.selenium.firefox.FirefoxDriver;
> > import org.openqa.selenium.support.ui.Select;

> > public class Testy {

> > 	private WebDriver driver;
> > 	private String baseUrl;
> > 	private boolean acceptNextAlert = true;
> > 	private StringBuffer verificationErrors = new StringBuffer();

> > 	@Before
> > 	public void setUp() throws Exception {
> > 		System.setProperty("webdriver.gecko.driver", "C:\\Apps\\geckodriver-v0.11.1-win64\\geckodriver.exe");
> > 		driver = new FirefoxDriver();
> > 		baseUrl = "http://avok.herokuapp.com/";
> > 		driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);
> > 	}

> > 	@Test
> > 	public void doIt() throws Exception {
> > 		long time = System.currentTimeMillis();
> > 		long start = time;
> > 		for (int i = 0; i < 100; i++) {
> > 			makeRequest();
> > 			long newTime = System.currentTimeMillis();
> > 			System.out.println(newTime-start);
> > 			time = newTime;
> > 		}
> > 	}

> > 	public void makeRequest() throws Exception {
> > 		driver.get(baseUrl + "/");
> > 		driver.findElement(By.xpath("//a[contains(text(),'Request\n									form')]")).click();
> > 		driver.findElement(By.id("name")).clear();
> > 		driver.findElement(By.id("name")).sendKeys("Dj. Mazko");
> > 		driver.findElement(By.id("email")).clear();
> > 		driver.findElement(By.id("email")).sendKeys("mail@mail.com");
> > 		driver.findElement(By.id("programme")).clear();
> > 		driver.findElement(By.id("programme")).sendKeys("asd");
> > 		new Select(driver.findElement(By.id("degree"))).selectByVisibleText("Msc");
> > 		new Select(driver.findElement(By.id("department"))).selectByVisibleText("Faculty of Science and Technology");
> > 		new Select(driver.findElement(By.id("language"))).selectByVisibleText("Estonian");
> > 		driver.findElement(By.cssSelector("option[value=\"Estonian\"]")).click();
> > 		driver.findElement(By.id("textType")).clear();
> > 		driver.findElement(By.id("textType")).sendKeys("asd");
> > 		driver.findElement(By.cssSelector("div.note-editable.panel-body")).click();
> > 		driver.findElement(By.cssSelector("input.btn.btn-primary")).click();
> > 	}

> > 	@After
> > 	public void tearDown() throws Exception {
> > 		driver.close();
> > 		driver.quit();

> > 		String verificationErrorString = verificationErrors.toString();
> > 		if (!"".equals(verificationErrorString)) {
> > 			fail(verificationErrorString);
> > 		}
> > 	}

> > 	private boolean isElementPresent(By by) {
> > 		try {
> > 			driver.findElement(by);
> > 			return true;
> > 		} catch (NoSuchElementException e) {
> > 			return false;
> > 		}
> > 	}

> > 	private boolean isAlertPresent() {
> > 		try {
> > 			driver.switchTo().alert();
> > 			return true;
> > 		} catch (NoAlertPresentException e) {
> > 			return false;
> > 		}
> > 	}

> > 	private String closeAlertAndGetItsText() {
> > 		try {
> > 			Alert alert = driver.switchTo().alert();
> > 			String alertText = alert.getText();
> > 			if (acceptNextAlert) {
> > 				alert.accept();
> > 			} else {
> > 				alert.dismiss();
> > 			}
> > 			return alertText;
> > 		} finally {
> > 			acceptNextAlert = true;
> > 		}
> > 	}

> > }


