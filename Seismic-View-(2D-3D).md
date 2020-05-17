### Seismic View
Path - `pages/td_seismic_view.py`

* `TD_Seismic_View.validate_2d_seismic_displaying(reference_file)` - Method to assert the similarity of displayed seismic data in the 2D Seismic view. If similarity >= `DEFAULT_SIMILARITY` returns `True`, else `False`.

`reference_file :: string - Path to the file for Image Comparison (2D Seismic view). The same size (resolution) required.

***

* `TD_Seismic_View.validate_3d_seismic_displaying(reference_file)` - Method to assert the similarity of displayed seismic data in the 3D Seismic view. If similarity >= `DEFAULT_SIMILARITY` returns `True`, else `False`.

`reference_file :: string - Path to the file for Image Comparison (3D Seismic view). The same size (resolution) required.

***

* `TD_Seismic_View.turn_cube(direction, N)` - Turning cube N times in the selected direction

`direction :: string - 'left'/'right'/'top'/'bottom'`

`N :: integer`
