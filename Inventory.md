### Inventory
Path - `pages/inventory.py`

* `Inventory.check_on_seismic(seis_to_be_checked)` - Click on `seismic checkbox` in the inventory tree.

`seis_to_be_checked :: string - name of the seismic in the file path format (e.g. "/Users/aleksejpiskunov/Desktop/GV_test/test_data/seismics/2D_CRL300.sgy")`

![display_seismic](https://user-images.githubusercontent.com/32678416/82148166-54c71300-985b-11ea-8819-dc7fadfd24d2.png)

***

* `Inventory.setup_new_probe(seis_title, *args, **kwargs)` - Creates a new probe with/out optional parameters. Has an embedded assert for a created probes.

_Required arguments:_

`seis_title :: string - path to seismic file (e.g. "/Users/aleksejpiskunov/Desktop/GV_test/test_data/seismics/2D_CRL300.sgy")`

_Optional arguments:_

`seis_type :: string - '2D' or '3D'`

`probe_type :: string - 'Inline'/'Xline'/'Slice'/'Trace'`

`il_range :: list[int]`

`xl_range :: list[int]`

`tr_range :: list[int]`

`t_range :: list[int]`

_Example:_

> `inventory = Inventory(browser)`
>
> `inventory.setup_new_probe(TB.Seismic_Test_Data.F3_DEMO_I200, seis_type='3D', probe_type='Xline',`
>                               `il_range=[210, 280], xl_range=[750], t_range=[400, 1000])`

![NewProbe](https://user-images.githubusercontent.com/32678416/82148222-a079bc80-985b-11ea-988b-f5e1d4a8f5c5.png)

***

* `Inventory.display_first_probe(probe_type)` - Click on the first giving probe type checkbox in the inventory tree

`probe_type :: string - 'Inline'/'Xline'/'Slice'/'Traces'`

***

* `Inventory.display_all_probes(seismic_name)` - Click on the all disabled probe checkboxes for the seismic volume

`seismic_name :: string - Parent element of probes in the inventory tree (e.g. "/Users/aleksejpiskunov/Desktop/GV_test/test_data/seismics/2D_CRL300.sgy")`