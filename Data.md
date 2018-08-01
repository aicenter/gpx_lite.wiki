### Data

Parser reads [gpx](http://www.topografix.com/GPX/1/1/) data and extracts following xml tags and attributes:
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
Rest of the taga is ignored, their attributes, values, and text.  
  
 Gpx | Trk | Trkseg | Trkpt 
------------ | ------------- | ------------- | ------------- 
 ~metadata~    | ~cmt~           | ~extensions~    | ~ele~ 
 ~extensions~  | ~desc~  | |  
  | ~src~ | | 
  | ~link~ | | 
  | ~type~ | | 
  | ~extensions~ | | 
