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

Mapping Algorithm:
For each emoji in the list of supported emojis:
{
  compare (emotion 1 from input to emotion 1 of the emoji)
}

Example:
I take an image of myself smiling. The API returns the following emotion values:
```
Happy: 0.95
Surprised: 0.10
Angry: 0.00
Sad: 0.00
Disgusted: 0.00
Afraid: 0.05
```

We have a list of supported emojis. Some examples might be:

Smile emoji:
Happy: 1.00
Surprised: 0.00
Angry: 0.00
Sad: 0.00
Disgusted: 0.00
Afraid: 0.00

Frown emoji:
Happy: 0.00
Surprised: 0.00
Angry: 0.00
Sad: 1.00
Disgusted: 0.00
Afraid: 0.00

Confused emoji:
Happy: 0.10
Surprised: 0.50
Angry: 0.05
Sad: 0.00
Disgusted: 0.10
Afraid: 0.20

For each emoji, I compare the emotion coefficients and calculate a total similarity value for that emoji.