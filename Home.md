Welcome to the Cipher.py wiki!

# First Words
Im creating this for fun and giving my best to give you enough space to work out your own series of Keys to encode and decode your Data. I also created a lot of Error Messages to lead you to the right direction. Also i want to make it as easy as posslible for you to create own Keys.
I´ll update more Content as soon as i can. Have fun  

# Create Instances

This is how an instance should be created. A String is given as parameter and builds the Object that gets encoded or decoded.
                         
                         import Cipher
                         cp = Cipher("Hello World")

## Printing the String

                         print(cp.sentence)
                         cp.out_sentence()

## Changing String

                         cp.sentence = "Hello Chickenwing"

# Actual List of Letter

                         1: ' ', 2: '!', 3: '"', 4: '#', 5: '$', 6: '%', 7: '&', 8: "'", 9: '(', 10: ')', 11: '*',
                         12: '+', 13: ',', 14: '-', 15: '.', 16: '/', 17: '0', 18: '1', 19: '2', 20: '3', 21: '4',
                         22: '5', 23: '6', 24: '7', 25: '8', 26: '9', 27: ':', 28: ';', 29: '<', 30: '=', 31: '>',
                         32: '?', 33: '@', 34: 'A', 35: 'B', 36: 'C', 37: 'D', 38: 'E', 39: 'F', 40: 'G', 41: 'H',
                         42: 'I', 43: 'J', 44: 'K', 45: 'L', 46: 'M', 47: 'N', 48: 'O', 49: 'P', 50: 'Q', 51: 'R',
                         52: 'S', 53: 'T', 54: 'U', 55: 'V', 56: 'W', 57: 'X', 58: 'Y', 59: 'Z', 60: '[', 61: '\\',
                         62: ']', 63: '^', 64: '_', 65: '`', 66: 'a', 67: 'b', 68: 'c', 69: 'd', 70: 'e', 71: 'f',
                         72: 'g', 73: 'h', 74: 'i', 75: 'j', 76: 'k', 77: 'l', 78: 'm', 79: 'n', 80: 'o', 81: 'p',
                         82: 'q', 83: 'r', 84: 's', 85: 't', 86: 'u', 87: 'v', 88: 'w', 89: 'x', 90: 'y', 91: 'z',
                         92: '{', 93: '|', 94: '}', 95: '~'

# Caesar_Cipher
If you want to encode your String you need to give one Number as Parameter. 
The Parameter decides how much we raise the Number in our List.

                         cp.enc_caesar_cipher(3)
If you want to decode it back to its first state you need to give the same Parameter as in the enc function.

                         cp.dec_caesar_cipher(3)

## Example
Look at the Actual List of Letter if you want to see the shift

                         cp = Cipher("Hello World!")
                         cp.out_sentence()
                         cp.enc_caesar_cipher(3)
                         cp.out_sentence()
                         cp.dec_caesar_cipher(3)
                         cp.out_sentence()

# Letter to Number
This function swaps the letters in a sentence for its counternumber
Look at the Actual List of Letter if you want to see the swap. This function unses the List for swapping.



## Example
                         cp = Cipher("Hello")
                         cp.out_sentence()
                         cp.enc_letter_to_number()
                         cp.out_sentence()
                         cp.dec_letter_to_number
                         cp.out_sentence()

# Create Letter Number List

## Coming soon








