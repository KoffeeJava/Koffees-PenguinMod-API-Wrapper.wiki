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
{'success': True, 'id': '01JRPXPPAN5ABW5E4JWPBHDTJZ', 'username': 'koffeejava', 'real_username': 'KoffeeJava', 'badges': ['donator'], 'donator': True, 'rank': 1, 'bio': 'A very cool guy that likes coding.\n\nI can code in python and some rust.\n\n2763', 'myFeaturedProject': '0262339679', 'myFeaturedProjectTitle': 1, 'followers': 1, 'canrankup': False, 'privateProfile': False, 'canFollowingSeeProfile': False, 'isFollowing': False}
```
So we can just grab the value of bio by using `["bio"]` after the user_meta variable.

Now we should get,

```
A very cool guy that likes coding.

I can code in python and some rust.

2763
```
Yay ! We now got the bio!

## The fully script
```python
import kpaw

kpaw.setUserAndToken("YOUR-USERNAME", "YOUR-TOKEN")

kpaw.getUserMeta("koffeejava")
print(kpaw.user_meta["bio"])
```