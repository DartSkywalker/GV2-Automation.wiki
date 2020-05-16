### IO Wizard
Path - `pages/io_wizard.py`

* `IOWizard.select_upload_file_rbutton()` - Select `Upload file` radiobutton in the I/O Wizard.

![ioupload](https://user-images.githubusercontent.com/32678416/82115671-ef94f400-976c-11ea-9037-3b2b84aa6b7c.png)

* `IOWizard.click_next_button()` - Click on the I/O wizard Next button.

![next1](https://user-images.githubusercontent.com/32678416/82115694-23701980-976d-11ea-95a9-a7b6ee0a2cbf.png)

* `IOWizard.click_on_add_file_seismic(input_file_path)` - Click on Add File button and send the name of the file. 
`input_file_path :: string (e.g. /Users/aleksejpiskunov/Desktop/GV_test/test_data/seismics/2D_CRL300.sgy)`

![addfile](https://user-images.githubusercontent.com/32678416/82115806-be68f380-976d-11ea-8e03-c1c0eac97e68.png)

* `IOWizard.is_the_correct_file_to_upload(input_file_path)` - Assert method to check whether the correct filename set to I/O wizard input
`input_file_path :: string (e.g. /Users/aleksejpiskunov/Desktop/GV_test/test_data/seismics/2D_CRL300.sgy)`

![assertupload](https://user-images.githubusercontent.com/32678416/82115846-fd974480-976d-11ea-91a8-0650ba949f7f.png)
