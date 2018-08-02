### Benchmark

gpxpy is a universal Python tool able to extract data from all tags according to gpx scheme. As a drawback it creates a lot of objects, is relatively slow, and can't parse large files.
The main difference of gpx-lite is that it has a much smaller set of objects, and uses incremental methods for reading and writing data. 


 size, Mb   | gpxpy(lxml), sec | gpxpy (xml), sec | gpx-lite parse, sec | gpx-lite iterparse, sec
-------| ------------ | ----------------- | -------------- | --------------------
 10 | 12.9  |  5.53    |  0.49  | 0.77
  50 | 62.18  |  28.34   | 2.6  | 3.6
  100 | 123.57  |  55.75  | 5.15  | 7.41
  200 | 249.16 | 113.03   | 10.59 | 14.62
  300 | 359.34  | 163.79   | 16.31  | 20.96  
  1300  |  n/a | n/a | n/a  | 87.84
  3200 | n/a | n/a | n/a | 235.49
##### Load time  for gpxpy (lxml and xml) and gpx-lite parse and iterparse methods.






