1. Relate bills to tips
```python
import seaborn as sns
import matplotlib.pyplot as plt

plt.subplots()
sns.scatterplot(x="total_bill", y="tip", data=tips)
display()
```

<br/>

2. Distinguish between smokers and non-smokers
```python
plt.subplots()
sns.scatterplot(x="total_bill", y="tip", hue="smoker", style="smoker", data=tips)
display()
```

<br/>

3. Distinguish between table sizes
```python
plt.subplots()
sns.scatterplot(x="total_bill", y="tip", size="size", data=tips)
display()
```

<br/>

4. Scale the size of the points
```python
sns.scatterplot(x="total_bill", y="tip", size="size", sizes=(10, 300), data=tips)
```
<br/>
