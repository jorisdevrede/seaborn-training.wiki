1. Return to the bar
   ```python
   sns.barplot(x="day", y="tip", data=tips)
   ```

<br/>

2. Go all pastel
   ```python
   sns.set_palette("pastel")
   sns.barplot(x="day", y="tip", data=tips)
   ```

<br/>

3. Create your own palette
   ```python
   sns.set_palette(sns.xkcd_palette(["neon purple", "acid green", "neon pink", "red"]))
   sns.barplot(x="day", y="tip", data=tips)   
   ```

<br/>