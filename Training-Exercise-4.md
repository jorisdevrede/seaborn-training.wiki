# Line
In this exercise you are going to get your hands on the lineplot. For this exercise you are going to use another dataset than in the previous ones.

<br/>

1. Load the "flights" dataset

   Load the dataset called "flights" using the [load_dataset](https://seaborn.pydata.org/generated/seaborn.load_dataset.html) and store it in a separate `flights` variable. Use the display function to get a feel for the contents.

<br/>

2. Plot average passengers per year

   The flights dataset contains two scalar values; the year and the passenger count. These two values can be plotted against each other using a lineplot. Can you create a [lineplot](https://seaborn.pydata.org/generated/seaborn.lineplot.html) with the year on the `x` axis and the passengers on the `y` axis?

<br/>

3. Plot without confidence

   When a lineplot is given more measurements for a value (e.g. more passenger counts per year) then it will draw the mean as a line, with the 95% confidence interval around the mean. While this is a nice and informative feature, it can be time consuming to compute with large datasets. That's why you can also create a lineplot without a confidence interval. 

<br/>[Solutions to Exercise 4](https://github.com/jorisdevrede/seaborn-training/wiki/Solutions-Exercise-4)<br/><br/>