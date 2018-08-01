
### Examples of usage

```python
import gpx_parser as parser

with open('file_name', 'r') as gpx_file:
    gpx = parser.iterparse(gpx_file)
    #gpx = parser.parse(gpx_file)  # a bit faster than iterparse, but can't handle large files
print("{} tracks loaded".format(len(gpx)))
```
Iterate over tracks, segments, and points.
```python
for track in gpx:
   print(track)
    for segment in track:
        print(segment)
        for point in segment:
            print(point)
```
