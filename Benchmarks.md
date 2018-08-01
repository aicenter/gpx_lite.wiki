### Benchmark


Load time (in seconds) for gpxpy (lxml and xml.etree) and gpx-lite parse and iterparse methods.


 size  | gpxpy + lxml | gpxpy + xml.etree | gpx-lite parse | gpx-lite iterparse 
-------| ------------ | ----------------- | -------------- | --------------------
  10 Mb| 12.9  |  5.53    |  0.49  | 0.77
  50 Mb| 62.18  |  28.34   | 2.6  | 3.6
  100 Mb | 123.57  |  55.75  | 5.15  | 7.41
  200 Mb| 249.16 | 113.03   | 10.59 | 14.62
  300 Mb| 359.34  | 163.79   | 16.31  | 20.96  
  1.3 Gb |  n/a | n/a | n/a  | 87.84
  3.2 Gb | n/a | n/a | n/a | 235.49








