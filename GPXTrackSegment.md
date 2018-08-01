### Attributes

```python
 seg.points               # list of points [GPXTrackPoint](https://github.com/aicenter/gpx_lite/wiki/GPX) 
```
#### Methods:
```python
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