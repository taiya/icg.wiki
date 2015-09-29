#Lab 3 - Rasterization
In this lab we will work on basic algorithms for rasterization. Rasterization is the process of representing a continuous geometric shape by a set of discrete pixels. We will be looking at two basic geometric primitives: line segments and triangles.

## Rasterize a line segment
We will implement the **mid-point** algorithm (p.163-165 in the text book). 
First of all, we need to implement the implicit line equation (p.163):

```cpp
float LineEquation(const vec2 & p0, const vec2 & p1, float x, float y){
    //compute the implicit line equation -- four terms
    //(y0 - y1) x + (x1 - x0) y + x0y1 -x1y0

    float result = 0;
    result += (p0[1] - p1[1]) * x;
    result += (p1[0] - p0[0]) * y;
    result += p0[0] * p1[1];
    result += - (p1[0] * p0[1]);
    return result;
}
```

Next, we do the **x-incremental loop** to draw the line. 

**note:** when the two end point of the line has a larger difference in the y-direction than the x-direction (i.e. |m|>1), the mid-point algorithm should be operating in a y-incremental way. That part is left for your own practice. An assertion error will be generated if this hypothesis is not satisfied.

```cpp
assert(lineStart[0]<lineEnd[0]); ///< sorted!
float xDiff = std::abs(lineStart[0] - lineEnd[0]);
float yDiff = std::abs(lineStart[1] - lineEnd[1]);
assert(xDiff > yDiff); ///< HP: |m|<1

int pixelStartX = (int) lineStart[0];
int pixelStartY = (int) lineStart[1];
image.ImageCordBound(pixelStartX, pixelStartY);

int pixelEndX = (int) lineEnd[0];
int pixelEndY = (int) lineEnd[1];
image.ImageCordBound(pixelEndX, pixelEndY);

//the midpoint algorithm
int y = pixelStartY;
int yDelta = (pixelEndY - pixelStartY) > 0 ? 1 : -1;
for (int x = pixelStartX; x < pixelEndX; ++ x){
    image(y, x) = black();
    if(LineEquation(lineStart, lineEnd, x + 1, y + 0.5*yDelta) * yDelta < 0)
        y += yDelta;
}
```

**too easy?** try to modify this code to rasterize a line using the *incremental* algorithm discussed in class!

## Rasterize a triangle - barycentric & interpolation

The triangle is rasterized using a simple algorithm: we go through every pixel in the image, calculate the pixel's **barycentric** coordinate, and check if the barycentric coordinates tell us whether the point is inside the triangle. 

### Computing the barycentric coordinates
We use the algorithm presented in the lecture for calculating the barycentric coordinates: *dividing the area of the triangle by the current pixel point, and compute the ratio of the area of the fragment against the total area of the triangle*

First, we need a function to calculate the triangle area:
```cpp
float triangleArea(const vec2 v0, const vec2 v1, const vec2 v2)
{
    vec2 AB = v1 - v0;
    vec2 AC = v2 - v0;
    return 0.5 * std::abs((AB[0] * AC[1] - AB[1] * AC[0]));
}
```

### Testing if a pixel is within the triangle with barycentric coordinates
Next, we go through every pixel in the image and test its barycentric coordinates: **they must be all positive and they must sum up to one for a point to be inside the triangle!** Since the area is always positive, we only require them to sum up to be one.


```cpp
float TotalArea = triangleArea(v0, v1, v2);
//rasterize the triangle   
for (int row = 0; row < image.rows; ++row) {
    for (int col = 0; col < image.cols; ++col) {
        vec2 pt(col, row);          
        float alpha = triangleArea(v1, v2, pt) / TotalArea;
        float beta = triangleArea(v0, v2, pt) / TotalArea;
        float gamma = triangleArea(v0, v1, pt) / TotalArea;

        if (std::abs( (alpha + beta + gamma) - 1) < 1e-5)
        {
            Colour pixel = black(); 
            image(row, col) = pixel;
        }
    }
}
```
### Colouring a triangle by interpolating with barycentric coordinates
Assume the three triangle vertices are coloured in RED, GREEN and BLUE. We can use barycentric coordinate to colour any pixel within the triangle, by interpolating the colour of its vertices. This allows us to visualize the variation of the barycentric coordinates inside of the triangle. In **OpenGL**, discussed later in the course, 
this interpolation operation will happen automatically within the graphic card driver.

To do this, we simply change the line of code where the pixel colour is being calculated:

```cpp
Colour pixel = red() * alpha + green() * beta + blue() * gamma;
```

![Colour triangle demo image](https://github.com/luckysama/icg/blob/master/images/colortriangle.png)

## Aliasing in line rasterization (Figure 9.34 on page 212)

When we drawing a lot of lines with close but different directions together, interesting aliasing phenomena take place. Perform the following experiment to verify this effect. The reasons behind this problem will be explained in the lecture. 

We want to draw multiple lines, so, wrap your line drawing code as follows:

```cpp
for (int lend = 100; lend < 300; lend+=3){
    lineEnd[1] = lend;
    /// 
    /// Your line drawing function here
    ///
}
```
![Aliasing demo image](https://github.com/luckysama/icg/blob/master/images/aliasing.png)