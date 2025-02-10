The overall gantry geometry is by<br>
```
cfg.sid = Source-To-IsocenterDistance_Millimeters;
cfg.sdd = Source-To-DetectorDistance_Millimeters;
```

The detector can be positioned slightly off-center relative to isocenter. This is specified by<br>
```
cfg.col_offset = ColumnOffset_Columns;
cfg.row_offset = RowOffset_Rows;
```
which give the relative offset in the u and v direction respectively, in units of columns and rows. <br>

This can be used to achieve quarter detector offset.<br>


The lateral center of the detector, in units of columns, is
```
cfg.col_center = (1 + cfg.col_count)/2.0 - cfg.col_offset;
```
The longitudinal center of the detector, in units of rows, is
```
cfg.row_center = (1 + cfg.row_count)/2.0 - cfg.row_offset;
```

<br>


[Back to Main menu](https://github.com/xcist/documentation/wiki)