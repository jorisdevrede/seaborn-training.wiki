# Scatter
In this exercise you are going to work with the scatterplot of the Seaborn package. The scatterplot is a visualization that creates points on a grid.

<br/>

1. Relate bills to tips

   You are going to make your first plot which is a [scatterplot](https://seaborn.pydata.org/generated/seaborn.scatterplot.html). The `data` for this plot is the tips dataset that you created in exercise 1, the `x` axis is the total_bill and the `y` axis are the tips. 

   **HINT** The Seaborn package is based on the pyplot functionality in matplotlib. You will need the `subplots` function of this package to do some figure management in your Databricks Notebooks to display your visualizations correctly. 
   ```python
   import matplotlib.pyplot as plt

   plt.subplots()
   ```
   Start each cell in your notebook with a `plt.subplots()` for each individual plot that you want to draw.

   **HINT** Use an empty `display()` function to draw the plot in your notebook.

<br/>

2. Distinguish between smokers and non-smokers

   The plot functions have extra parameters that can easily change the look and feel of your plot to make certain aspects of your data stand out. To visually split the points of scatterplot into smokers and non-smokers you can use a different color (`hue`) and style marker (`style`).

   **HINT** You can feed the plot parameters a column name to dynamically display a different visualization based on column values.

   **HINT** Don't forget to use the plt.subplots() and display() functions before and after the plot functions, if you want to use a separate notebook cell.

<br/>

3. Distinguish between tables sizes

   You can also differentiate the points in your plot using different sizes. This visualization lends itself particularly well to show the different table sizes in your tips plot. Make a scatterplot shows this distinction.

<br/>

4. Scale the size of the points

   In the plot of step 3 the points are different sizes, but it's not very clear to see. That's because the range of the sizes is limited by default. Can you plot the table sizes with an increased range?

   **HINT** Try the tuple `(10, 300)` as the size range parameter.



<br/>[Solutions to exercise 2](https://github.com/jorisdevrede/seaborn-training/wiki/Solutions-Exercise-2)<br/><br/>
