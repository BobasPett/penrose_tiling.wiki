I constructed the tiling just using these triangle replacement rules, there should be some terrible pictures of them on the tab to the right.

General idea... 

    public ArrayList<ArrayList<Double>> fatTriangle(...){
        fatTriangle(...);
        fatTriangle(...);
        thinTriangle(...);
    }

    public ArrayList<ArrayList<Double>> thinTriangle(...){
        thinTriangle(...);
        fatTriangle(...);
    }
    
For actually drawing the triangles I was thinking: suppose you were given either a fat or thin triangle and it wasn't drawn at an angle (ie it was drawn with the non-equal side parallel to the x-axis), from there its much more simple to get the points for drawing the new triangles. So I for every triangle rotated it to fit the conditions above, calculated the points, then rotated them back.

![](http://s9.postimg.org/jr67xmkpb/Screen_Shot_2016_04_16_at_6_38_38_AM.png)#Penrose Tiling  
![]([url=http://postimg.org/image/bppukbkgn/][img]http://s15.postimg.org/bppukbkgn/triangle_Impage.jpg[/img][/url])![]([url=http://postimg.org/image/bppukbkgn/][img]http://s15.postimg.org/bppukbkgn/triangle_Impage.jpg[/img][/url])