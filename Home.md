**TADES - <ins>Ta</ins>tting <ins>Des</ins>ign made easy with this tool!**

Via short textual description a graphical output is given. This output shows a manual for tatting objects - other names are: _Occhi_, _Frivolité _or in German: _Schiffchenspitze_.

This tool delivers some examples to get to know the feateres. Current status is _in development_, but you can use it already. Here is an example how the tool looks like. I used an example from [pinterest](https://www.pinterest.de/pin/3096293484074732/), which I adapted as I used it when I worked on this beautiful snowflake myself:

<kbd>![tatting](https://user-images.githubusercontent.com/78655500/196031693-7a682b61-5912-4d1c-85ac-ecf71c275941.png)</kbd>

The usage is very simple:
* Describe repeating objects once >> use a R and a number describing a ring, use a C and a number describing a chain
* Rings and Chains consist of number of double knots, decorative picots: P, small connection picots: p

As a sample, the following lines would show such a ring:

`R0:2 P 2 p 3 P 3 p 2 P 2`

<kbd>![ring0](https://user-images.githubusercontent.com/78655500/196032781-093d51a2-1f84-41e6-b13d-34303d217598.png)</kbd>

If you want to get a ring that is more similar to a circle ore a thinner ring, add a value in brackets giving the angle of the ring in degree, meaning an integer value between 1 and 179. Default value is 60. As example, the following image bases on an angle of 80 degrees:

`R1[80]:2 P 2 p 3 P 3 p 2 P 2`

<kbd>![ring](https://user-images.githubusercontent.com/78655500/196032608-c973f5d4-0e47-4c28-b463-1ddd147a7848.png)</kbd>

The same comes with chains:

`C0:2 P 2 p 3 P 3 p 2 P 2`

<kbd>![chain0](https://user-images.githubusercontent.com/78655500/196033156-55e4d226-d1f4-4cb0-87a0-2466d3f05348.png)</kbd>

You can change the curvation by giving a number in brackets, which is the ratio of width divided by height as integer value starting with 2. Default value is 5. As the smallest allowed ratio is 2, this is the largest curvation and looks like this:

`C1[2]:2 P 2 p 3 P 3 p 2 P 2`

<kbd>![chain2](https://user-images.githubusercontent.com/78655500/196033485-09049c60-81ab-4a47-af70-984f6bf0e278.png)</kbd>

Combining rings and chains can be done via _figures_. In a _figure_ (the name may not start with "C", "R" or "TEXT") in a similar syntax existing obcjects are combined, which may be rings, chains or other previously defined figures. Example: a ring and a chain are defined. Then, both are combined in _figure _F1:

`R1[80]:2 P 2 p 3 P 3 p 2 P 2`

`C1[3]:2 P 2 P 2 P 2`

`F1:R1 C1{15}`

<kbd>![figure0](https://user-images.githubusercontent.com/78655500/196033765-44835fe2-4cfe-440f-812c-213d5a4aee5e.png)</kbd>

As we can see in the example, there is a new syntax object included: curly braces. In such braces added to a ring, chain or figure, this objects is rotated by the angle (in degrees) which is described inside the braces.

When we now add a new figure consisting of above defined figure F1 several times with appropriate rotation, we can get a new beautiful template:

`Z:F1 F1{30} F1{60} F1{90} F1{120} F1{150} F1{180} F1{210} F1{240} F1{270} F1{300} F1{330}`

<kbd>![figure1](https://user-images.githubusercontent.com/78655500/196034169-38ad07fb-fec7-45dc-ad07-9f3c40598daf.png)</kbd>

Output can be done with colors:

`Z1(650,300){color=blue}:Z`

`Z2(650,300){color=red}:F1`

<kbd>![figure2](https://user-images.githubusercontent.com/78655500/196034273-a08f8c74-9a1d-4c20-bada-b53ad341c01c.png)</kbd>
