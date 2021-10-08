

#######APPIUM##################
Install appium
	start appium
Install android sdk
	Start android studio
		Emulator Tools > AVD Manager
	Simply "Wipe data" to fix this issue.
	adb kill-server
	
	Get devices
	cd C:\Users\tuyen.lequang\AppData\Local\Android\Sdk\platform-tools
		adb devices
		get device name
	provide the correct set of Desired Capabilities (most important)
		{
		  "platformName": "Android",
		  "appium:platformVersion": "9.0",
		  "appium:deviceName": "emulator-5554",
		  "appium:appPackage": "com.uat.topenfintech",
		  "appium:appActivity": "com.uat.topenfintech.MainActivity"
		}

	real device
		start usb debugging mode
			about > build number > tab 7 times
	get apk info
		http://www.automationtestinghub.com/apppackage-and-appactivity-name/
		install APK info
		
##Inspect element##

Clound: Browserstack; Appium Desktop Inspector and UIAutomatorViewer

	#UIAutomatorViewer
	C:\Users\tuyen.lequang\AppData\Local\Android\Sdk\tools\bin
	uiautomatorviewer.bat

	#Appium Desktop Inspector
	get UI inspect
		using cloud device
			Browserstack: https://app-live.browserstack.com/dashboard#os=android&os_version=8.0&device=Samsung+Galaxy+Tab+S3&zoom_to_fit=true&full_screen=true&speed=1
		install appium inspector https://github.com/appium/appium-inspector/releases
		https://support.testsigma.com/support/solutions/articles/32000025611-using-appium-desktop-to-inspect-mobile-web-canvas-app-from-browserstack	
		provide the correct set of Desired Capabilities (most important)
		{  "device": "emulator-5554",  "os_version": "9.0",  "app": "c:\\fintech.apk"}
		{
		  "platformName": "Android",
		  "appium:platformVersion": "9.0",
		  "appium:deviceName": "emulator-5554",
		  "appium:appPackage": "com.uat.topenfintech",
		  "appium:appActivity": "com.uat.topenfintech.MainActivity"
		}
##########################################################

create appium test 

###########exsample with emulator AppiumTest.py############
import unittest
from appium import webdriver


class AppiumTest(unittest.TestCase):
    dc = {}
    driver = None

    def setUp(self):
        # This is the Application and ‘app’ desired capability to specify a path to Appium.
        self.dc['app'] = "c:\\eribank.apk"
        # appPackage and appActivity  desired capability specify app details to Appium
        self.dc['appPackage'] = "com.experitest.ExperiBank"
        self.dc['appActivity'] = ".LoginActivity"
        # platformName desired capability specify platform detail to Appium
        self.dc['platformName'] = 'Android'
        # deviceName desired capability specify the device id detail to Appium
        # device id is got from running adb devices command in PC
        self.dc['deviceName'] = 'emulator-5554'
        # Creating the Driver by passing Desired Capabilities.
        self.driver = webdriver.Remote("http://localhost:4723/wd/hub", self.dc)

    def testFirstAutomation(self):
        if len(self.driver.find_elements_by_xpath("//*[@text='OK']")) > 0:
            self.driver.find_element_by_xpath("//*[@text='OK']").click();
        # Find location of Elements and perform action.
        self.driver.find_element_by_xpath("//*[@text='Username']").send_keys('company')
        self.driver.find_element_by_xpath("//*[@text='Password']").send_keys('company')
        self.driver.find_element_by_xpath("//*[@text='Login']").click()

    def tearDown(self):
        self.driver.quit()


if __name__ == '__main__':
    unittest.main()