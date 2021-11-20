# Status Bar
The runtime status bar at the bottom of the screen shows information about what your code is doing or has done.

While a cell is executing it shows what code is currently being executed:

![image](https://user-images.githubusercontent.com/2152569/142709229-f90ba42b-76bd-44cc-a7e3-0dd0ad77ba84.png)

Each section here responds to a stack frame and clicking on each will open the source code which is being executed. Here it's calling into pandas' `read_csv` which then calls into `_read`. For long-running cells this can be used to give an idea of where time is being spent.

Sometimes the stacks can get quite deep and it can be difficult to read what is happening. When this occurs the expand arrow on the left can be used to see all of the frames:

![image](https://user-images.githubusercontent.com/2152569/142709259-ec3bfb7c-b524-4783-8c32-1d7e141abf7d.png)

While executing code you may also see a small green arrow beside the cell- this indicates the line of code which is currently being executed:

![image](https://user-images.githubusercontent.com/2152569/142709291-830f4c1e-e07c-40f0-a2ad-77cb40fd38c5.png)

# Variable Inspector
Colab's variable inspector allows viewing information about the variables declared in your program's global scope and tracking progress of executing code.

The variable inspector can be opened from the ![image](https://user-images.githubusercontent.com/2152569/142709315-026cc2e9-9e3e-40d5-a012-1436e337bc46.png) button in the toolbar to the left.

Once it's open it will populate with the values of all global variables, including the type and shape and value.

![image](https://user-images.githubusercontent.com/2152569/142709334-f5a4257a-38f6-4ff0-aeb9-7ad036e01e73.png)

While your program is running variables can also be displayed inline in the code editor:

![image](https://user-images.githubusercontent.com/2152569/142709350-8e55d116-f46e-4809-a271-3d1208b00246.png)
