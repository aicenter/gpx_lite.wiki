##Parsed data 
 Parsed tags                                          | Ignored tags  
:--------------------------------------------------:   |:---------------:
  ```xml
 <gpx>                                                  |<gpx>   
  version                                               | version    
  creator                                               | creator     
    <metadata>                                          |    <metadata>    
    <wpt>                                               |    <wpt>   
    <rte>                                               |    <rte>   
    <trk>                                               |    <trk>   
       <name>                                           |        <name>      
       <cmt>                                            |        <cmt> 
       <desc>                                           |        <desc> 
       <src>                                            |        <src> 
       <link>                                           |        <link> 
       <number>                                         |        <number> 
       <type>                                           |        <type> 
       <extensions>                                     |        <extensions> 
       <trkseg>                                         |        <trkseg> 
           <trkpt>                                      |             <trkpt>  
            lat=" "                                     |              lat=" "
            lon=" "                                     |              lon=" "  
                <ele>                                   |                   <ele>  
                <time>                                  |                   <time> 
           </trkpt>                                     |             </trkpt>   
           <extensions>                                 |              <extensions>  
       </trkseg>                                        |        </trkseg> 
    </trk>                                              |    </trk> 
    <extensions>                                        |    <extensions> 
</gpx>                                                  |</gpx>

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
gpx.contains(track)          # = gpx.tracks.contains(track)
gpx.append(track)            # = gpx.tracks.append(track)
gpx.extend(tracks)           # = gpx.tracks.extend(tracks)
gpx.remove(track)            # = gpx.tracks.remove(tracks)

gpx.clone()                  # deepcopy of the object
gpx.to_xml()                 # gpx as xml string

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
 track.contains(segment)    
 track.append(segment)      
 track.extend(segmengs) 
 track.remove(segment)      
 track.to_xml()   
 track.clone()  
          
 track.get_points_no()      # total number of all points in the track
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
 seg.contains(segment)   
 seg.append(segment)     
 seg.extend(segmengs)     
 seg.remove(segment)    
  
 seg.to_xml()             
 seg.clone()               
 ```
 ##### GPXTrackPoint
 ```
#Attributes:
 point.latitude         
 point.longitude        
 point.time             
 
#Methods:
 point.to_xml()         
```

