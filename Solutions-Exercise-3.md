1. Show average tips per day of the week
   ```python
   sns.barplot(x="day", y="tip", data=tips)
   ```

<br/>

2. Switch orientation
   ```python
   sns.barplot(x="tip", y="day", data=tips)
   ```

<br/>

3. Show tip distribution per day of the week
   ```python
   sns.boxplot(x="day", y="tip", data=tips)
   ```

<br/>

4. Split distribution by lunch and dinner
   ```python
   sns.boxplot(x="day", y="tip", hue="time", data=tips)
   ```
   Notes:
   - Lunch is (probably) only served on Thursdays and Fridays.
   - More dinners are served in the weekend than during the week.

<br/>

Bonus
```python
sns.violinplot(x="day", y="tip", hue="sex", data=tips)
```

<br/>

