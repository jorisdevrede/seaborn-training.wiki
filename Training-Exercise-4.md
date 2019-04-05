# Line
In this exercise you are going to get your hands on the lineplot. For this exercise you are going to use another dataset than in the previous ones.

<br/>

1. Load the "flights" dataset

   Load the dataset called "flights" using the [load_dataset](https://seaborn.pydata.org/generated/seaborn.load_dataset.html) and store it in a separate `flights` variable. Use the display function to get a feel for the contents.

   **HINT** You can load multiple datasets by defining them separately in one of the top cells of your notebook.
   ```python
   x = sns.load_dataset("x")
   y = sns.load_dataset("y")
   ```

<br/>

2. Plot average number of passengers per year per month

   The flights dataset contains two scalar values; the year and the passenger count. These two values can be plotted against each other using a lineplot. Can you create a [lineplot](https://seaborn.pydata.org/generated/seaborn.lineplot.html) with the year on the `x` axis and the passengers on the `y` axis?

<br/>

3. Plot without confidence

   When a lineplot is given more measurements for a value (e.g. more passenger counts per year) then it will draw the mean as a line, with the 95% confidence interval around the mean. While this is a nice and informative feature, it can be time consuming to compute with large datasets. That's why you can also create a lineplot without a confidence interval.

<br/>

4. Plot the total number of passengers per year

   Find out how to plot the total number of passengers per year instead of the average per month

<br/>


5. Load the "fmri" dataset

   Let's load another dataset to create a different lineplot. The "fmri" example data is perfect for this. Can you load the data and find the two scalar columns?

<br/>

6. Line up the fmri data

   Create a lineplot with the fmri data in which time is the horizontal dimension and the other scalar the vertical dimension. Make it a default type plot that shows the 95% confidence interval.

<br/>

7. Split lines by event

   A lineplot can be split by category too, just like the other types of plots. Can you split the fmri lineplot by event type?
   

<br/>[Solutions to Exercise 4](https://github.com/jorisdevrede/seaborn-training/wiki/Solutions-Exercise-4)<br/><br/>