## Secure Encryption Challenge

**Category: Crypto**   
**Description:** I encrypted these top secret images with a key that I ensured was long enough! That means it shouldn't be possible to retrieve the flag, right?


--- 
### Solution
In this challenge we only get two images, a ```flag_encrypted.png``` and a ```road_encrypted.png```

![Flag and Road Image](./Flag_Road_encrypted.png)
*As we can see, we see nothing*

The description states, that a long key was used to encrypt them. This description remindes of the One-time-pad, where a key with the same length as the plain-text is xored with the plaintext (PT) to extract the ciphertext (CT) and vice versa:

```
PT ⊕ Key = CT
CT ⊕ Key = PT
```
Substituting ```PT ⊕ Key``` for ```CT```, we get:
```
PT = PT ⊕ Key ⊕ Key
```
This shows the inversability, when the key is xored twice. 
The "issue" with the One-time-pad is, the key can only be used once. We can guess from the description and the challenge, that this is not the case here and we can exploit exactly that. So guessing, we can reverse the encryption to the following equations:
```
Key ⊕ Flag = Flag_enc
Key ⊕ Road = Road_enc
```
When we now xor them, we get: 
```
Flag_enc ⊕ Road_enc
= Key ⊕ Road ⊕ Flag ⊕ Key 
= Road ⊕ Flag
```
For implementation we can use the following python code:
```
from PIL import Image
import numpy as np

def xor_pngs(f1, f2, out_png):
    img1 = Image.open(f1).convert('RGB')
    img2 = Image.open(f2).convert('RGB')

    arr1 = np.array(img1)
    arr2 = np.array(img2)
    
    xor_data = np.bitwise_xor(arr1, arr2)
    
    xor_image = Image.fromarray(xor_data.astype('uint8'))
    xor_image.save(out_png)
    print(f"Done")

xor_pngs('road_encrypted.png', 'flag_encrypted.png', 'output.png')
```
From that we get the final image with the flag:
![Output Image](./output.png)
