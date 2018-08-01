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
