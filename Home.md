### Data

Parser reads following tags and attributes from xml data:
```xml 
<gpx>                                              
 version                                                
 creator 
 <trk>                                              
       <name> 
       <number>  
       <trkseg>                                       
           <trkpt>                                      
            lat=" "                                     
            lon=" "                                  
                <time> 
           </trkpt>                                        
      </trkseg>
   </trk>               
</gpx>                                                
```
Ignored tags: 
  
 GPX | Trk | Trkseg | Trkpt 
------------ | ------------- | ------------- | ------------- 
 ~metadata~    | ~cmt~           | ~extensions~    | ~ele~ 
 ~extensions~  | ~desc~  | |  
  | ~src~ | | 
  | ~link~ | | 
  | ~type~ | | 
  | ~extensions~ | | 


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
##### GPX
  
```python
#Attributes:
gpx.tracks             
gpx.version                 
gpx.creator                  

# Methods:
len(gpx))                    # = len(gpx.tracks)
gpx[0]                       # = gpx.tracks[0]
gpx[1:3]                     # = gpx.tracks[1:3]
track in gpx                 # = track in gpx.tracks

gpx.append(track)            # = gpx.tracks.append(track)
gpx.extend(tracks)           # = gpx.tracks.extend(tracks)
gpx.remove(track)            # = gpx.tracks.remove(tracks)

gpx.clone()                  # deepcopy of the object
gpx.write_to_file(handler)   # writes gpx to file

```
##### GPXTrack
 ```python
#Attributes:
 track.name                 
 track.number               
 track.segments             # list of all segments in the track
 track.points               # list of all points from all the segments
 
#Methods:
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
##### GPXTrackSegment

```python
# Attributes
 seg.points               # list of points in the segment

#Methods:
 len(seg)                  
 seg[0]                  
 seg[::2]                 
 point in seg
 seg.append(point)     
 seg.extend(points)     
 seg.remove(points)
 
 seg.sort_by_time()     # chronologically sorts points in segment   
           
 seg.clone()               
 ```
 ##### GPXTrackPoint
 ```python
#Attributes:
 point.latitude         
 point.longitude        
 point.time            

#Methods:
 point1 == point2         # if latitude, longitude, and time are equal 
 ```
  


