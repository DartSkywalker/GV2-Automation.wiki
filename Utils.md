### IO Wizard
Path - `pages/io_wizard.py`

The module to handle all third party actions such as Image Comparison, functions to interact with Angular elements etc.

* `utils.move_and_click(driver, element)` - Workaround for clicking on Angular elements. Performing `ActionChains` way. 

`driver :: webdriver instance`

`element :: selenium found element`

_Example:_

> `dropdown_arrow = WebDriverWait(self.browser, DEFAULT_WAIT_TIME).until(`
>             `EC.visibility_of_element_located(InventoryLocators.PROBE_TYPE_DROP_DOWN))`
>
> `move_and_click(self.browser, dropdown_arrow)`

***

* `utils.create_locator_for_inventory(seis_title, template)` - Returns locator to find seismic or probe in the inventory tree, based on seismic input.

`seis_title :: string - filename.sgy`

`template :: string 'PLUGed' locator (e.g. "//span[contains(text(),'PLUG')]/mat-checkbox")`

***

* `utils.calculate_similarity(img1_path, img2_path)` -  Calculating the percentage of similarity between two images. Returns `float ` value of similarity (e.g. `98.997`)

`img1_path :: string - Absolute path to the first image.`

`img2_path :: string - Absolute path to the second image.`