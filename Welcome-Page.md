## Welcome page
Path - `pages/welcome_page.py`

* `WelcomePage.load()` - Allows you to load Geoviewer Main Page by accessing the default locator (`WelcomePageLocators.WELCOME_URL`)

* `WelcomePage.click_on_add_seismic()` - Click on the Add Seismic button on the Main Page

![gvdocs](https://user-images.githubusercontent.com/32678416/82115577-4cdc7580-976c-11ea-858f-d382d240181a.png)

* `WelcomePage.get_title()` - Method to get the Title of the page. Used for `assert` methods.