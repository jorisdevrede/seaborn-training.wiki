1. Load the "flights" dataset
   ```python
   flights = sns.load_dataset("flights")
   display(flights)
   ```

<br/>

2. Plot average passengers per year
   ```python
   sns.lineplot(x="year", y="passengers", data=flights)
   ```

<br/>

3. Plot without confidence
   ```python
   sns.lineplot(x="year", y="passengers", ci=None, data=flights)
   ```