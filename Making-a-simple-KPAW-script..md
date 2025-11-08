- First import the KPAW modal and define your username and token using the setUserAndToken function
```python
import kpaw

kpaw.setUserAndToken("YOUR-USERNAME", "YOUR-TOKEN")
```

- In this tutorial, we'll just fetch my bio! so we will use the getUserMeta function to get metadata from my PenguinMod account
``` python
kpaw.getUserMeta("koffeejava")
```
- Now we just need to print out the bio! When running the getUserMeta function, it stores the response to a variable called user_meta so we can do this!
```python
print(kpaw.user_meta)
```
But wait! we get an output of something like this:
```

```
