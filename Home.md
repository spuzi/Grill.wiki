# Welcome to Grill Master!
Grill Master to plan his next Grill Session. You can show him the optimal way to place all the meat and vegetables on the Grill and illustrate the proposal with a graphical arrangement of all the items on the Grill.

So we have to put some meat/vegetables on a grill. The info of the size is given by this JSON:

![](https://image.ibb.co/e4cCtU/dataJson.png)

I have resolved this problem by using recursivity. The first step is to start with an empty Grill like this:
![](https://image.ibb.co/kWSgL9/empty_Grill.png)

Then I have followed the strategy of getting the biggest food (so before start the recursivity I sorted the food by size). Once we have the biggest piece of food, we try to introduce it inside the grill:
![](https://image.ibb.co/hwdXSp/try_To_Introduce.png)

And now that the chuck is inside the grill, we can re-calculate 2 rectangles and start the recursivity for each one 
![](https://image.ibb.co/hMtML9/chunk_Inside.png)

The result is the program which automatically automatically organize the food to maximize the space used by following a recursive greedy algorithm: bigger first/smaller first.
![](https://preview.ibb.co/kS6af9/bigFirst.png)

![](https://preview.ibb.co/dWCLDU/small_First.png)

