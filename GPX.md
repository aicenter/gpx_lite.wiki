Root element of gpx schema; list of [GPXTracks](https://github.com/aicenter/gpx_lite/wiki/GPXTrack).

### Attributes:
```python
gpx.tracks                    #list of tracks   
gpx.version        
gpx.creator                  
```
### Methods:
```python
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