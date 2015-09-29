#CSC 305 - Lab 3 - Rasterization
Sept 30, 2015
University of Victoria

In this lab we will work on the basic algorithms on rasterization. Rasterization is the process of representing an abstract geometry piece with discrete pixels. We will be looking at two most basic type of geometry today: line segments and triangles.

## Rasterize a line segment

We use the mid-point algorithm in the text book (page 163-165). First of all, we need to implement the implicit line equation first (page 163):
```cpp
float LineEquation(const vec2 & p0, const vec2 & p1, float x, float y)
{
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

Next, we do the x-incremental loop to draw the line. When the two end point of the line has a larger difference in the y-direction than the x-direction, the mid-point algorithm should be operating in a y-incremental way. That part is left for your own practise.

```cpp
    float xDiff = std::abs(lineStart[0] - lineEnd[0]);
    float yDiff = std::abs(lineStart[1] - lineEnd[1]);
    if (xDiff > yDiff)
    {
        //going the x-direction
        //pre-processing the start and end points
        if (lineStart[0] > lineEnd[0])
        {
            //swap
            vec2 temp = lineStart;
            lineStart = lineEnd;
            lineEnd = temp;
        }
        int pixelStartX = (int)(lineStart[0]);
        int pixelStartY = (int)(lineStart[1]);
        image.ImageCordBound(pixelStartX, pixelStartY);

        int pixelEndX = (int)(lineEnd[0]);
        int pixelEndY = (int)(lineEnd[1]);
        image.ImageCordBound(pixelEndX, pixelEndY);

        //the midpoint algorithm
        int y = pixelStartY;
        int yDelta = (pixelEndY - pixelStartY) > 0 ? 1 : -1;
        for (int x = pixelStartX; x < pixelEndX; ++ x)
        {
            image(y, x) = black();

            if (LineEquation(lineStart,
                             lineEnd,
                             x + 1,
                             y + 0.5 * yDelta) * yDelta < 0)
            {
                y += yDelta;
            }
        }
    } else
    {
        //TODO: going the y-direction, increase the y-coordinate 1 by each step
        
    }
```

## Rasterize a triangle

The triangle is rasterized using a simple algorithm: we go through every pixel in the image, calculate that pixel's barycentric coordinate in the triangle, and see if that barycentric coordinate denotes a point inside of the triangle. We use the algorithm presented in the lecture for calculating the barycentric coordinates: dividing the area of the triangle by the current pixel point, and compute the ratio of the area of the fragment against the total area of the triangle.

First, we need a function to calculate the triangle area:
```cpp
float triangleArea(const vec2 v0, const vec2 v1, const vec2 v2)
{
    vec2 AB = v1 - v0;
    vec2 AC = v2 - v0;
    return 0.5 * std::abs((AB[0] * AC[1] - AB[1] * AC[0]));
}
```

Next, we go through every pixel in the image and test its barycentric coordinates. We also colour the pixel according to the barycentric coordinate, assuming the three vertices has colour RED, GREEN and BLUE. In this way we can better visualize the variation of the barycentric coordinate values inside of the triangle.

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
                Colour pixel = red() * alpha + green() * beta + blue() * gamma;
                image(row, col) = pixel;
            }
```

## Aliasing in drawing lines

Please look at figure 9.34 on your text book (page 212).

When we drawing a lot of lines with close but different directions together, interesting aliasing phenomenon happens. Please do the following experiment and see what happens. The details of why this would happen will be explained in the lecture.

In front of your line drawing routine, add:

```cpp
 for (int lend = 100; lend < 300; lend+=3)
    {
        lineEnd[1] = lend;
```

after your line drawing routine, close this for loop by adding a right bracelet:

```cpp
}
```
![Aliasing demo image](https://github.com/luckysama/icg/blob/master/images/aliasing.png)