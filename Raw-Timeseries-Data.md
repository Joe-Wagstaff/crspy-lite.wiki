# Raw Timeseries Data

### Input Data
The input data must be comprised of columns of the following variables:

| NAME           | UNITS          | DESCRIPTION    | REQUIRED FOR PROCESSING| REQUIRED FOR VISUALISATION|
|--------------|--------------|--------------|--------------|--------------|
| TIME| Datetime| Datetime of the observation. Format: "yyyy-mm-dd hh:mm:ss"| Yes | Yes |
| MOD| Count | Moderated neutron count for time interval. | Yes | Yes |
| PRESS | mb | Pressure sensor measurement. If data has two pressure measurements headered 'PRESS1' and 'PRESS2', crspy-lite will automatically select 'PRESS2' and use it for all processing purposes whilst then deleting 'PRESS1'. | Yes | Yes |
| TEMP | Celsius | External Temperature at the site. This would be an external reading.| Yes | Yes |
| E_RH | (%) | External Relative Humidity at the site. | Yes | No |
| I_RH | (%) | Relative humidity inside the sensor box. | No | Yes - used for QA plots |
| BATT| Volts | Voltage of the CRNS battery. | Yes | Yes |
| RAIN | mm | Rainfall at the site. | No | Yes |

Headings of the coloumns crspy-lite will look for are given by 'Name' in the table above.