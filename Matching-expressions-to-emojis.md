For facial recognition, once we have a list of expression coefficients from a given image, we need to map this to the respective emoji. For example, a result set might look like this (depending on the API):
```
Happy: 0.95
Surprised: 0.66
Angry: 0.03
Sad: 0.07
Disgusted: 0.02
Afraid: 0.13
```
Then we should take these coefficients and map them to the closest values in the list of emojis. We will have to define the coefficients for each emoji we want to support in this case.

We should also explore other ways of mapping facial expressions to emojis.