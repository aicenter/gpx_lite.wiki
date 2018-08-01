List of [GPXTrackSegments](https://github.com/aicenter/gpx_lite/wiki/GPXTrackSegment)
#### Attributes:
 ```python
 track.name                 
 track.number               
 track.segments             # list of segments 
 track.points               # list of all points  from all the segments
 ```
### Methods:
```python
 len(track)                
 track[0]                   
 track[::2]                
 segment in track
    
 track.append(segment)      
 track.extend(segmengs) 
 track.remove(segment)      
 track.clone()  
          
 track.remove_empty()       # removes empty segments from the track
 
```