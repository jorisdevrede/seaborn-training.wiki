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

<br/>

4. Plot the total number of passengers per year
   ```python
   sns.lineplot(x="year", y="passengers", data=flights, estimator='sum')
   ```

<br/>

5. Load the "fmri" dataset
   ```python
   fmri = sns.load_dataset("fmri")
   display(fmri)
   ```

<br/>

6. Line up the fmri data
   ```python
   sns.lineplot(x="timepoint", y="signal", data=fmri)
   ```

<br/>

7. Split lines by event
   ```python
   sns.lineplot(x="timepoint", y="signal", hue="event", data=fmri)
   ```

<br/>