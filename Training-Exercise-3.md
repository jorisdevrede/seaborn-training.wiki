# Bars and Boxes
In this exercise you are going to look at categorical plots using bars and boxes. These types of plots will show information about a value when split across a category.

<br/>

1. Show average tips per day of the week

   The simple [bar plot](https://seaborn.pydata.org/generated/seaborn.barplot.html) works very well for showing the averages per category. In this case you want to show the average tip (`y` axis) per day of the week (`x` axis). Which day has the highest average tip?

<br/>

2. Switch orientation

   You can change the orientation of the plot from vertical to horizontal by switching the values of the `x` and `y` axes. Give it a try and see what happens.

<br/>

3. Show tip distribution per day of the week

   While the barplot is good for visualizing averages, the [boxplot](https://seaborn.pydata.org/generated/seaborn.boxplot.html) will show you the distribution of values across a category. Let's visualize the distribution of the tips per day of the week using a boxplot to see which day has the largest spread.

<br/>

4. Split distribution by lunch and dinner
   
   In exercise 2 you distinguished between smokers and non-smokers using color. You can do the same for lunch and dinner in the boxplot of step 3. What information can you derive from this new visualization?

   **HINT** When you are unsure which column holds the data about lunch and dinner, you can look it up with the `display()` function on the `tips` dataset.

<br/>

<details>
<summary>Bonus (Optional)</summary>
<br/>

There are more variations to the boxplot theme, for example the violinplot. Can you make a violinplot on tips per day of the week, which is split by men and women?

<br/>

</details>



<br>[Solutions to Exercise 3](https://github.com/jorisdevrede/seaborn-training/wiki/Solutions-Exercise-3)<br/><br/>