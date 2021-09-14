# Intro
Im creating this for fun and giving my best to give you enough space to work out your own series of Keys to encode and decode your Data. I also created a lot of Error Messages to lead you to the right direction. Also i want to make it as easy as posslible for you to create own Keys. I´ll update more Content as soon as i can. Have fun  
---------------------------------------------------------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------------------------------------------------------
# Downloading
## This is how you install cipher_encdec and import it to your Code
### First open your CMD and type 

                pip install cipher_encdec

### To import it to your Code you need to type

                from cipher_secure import Cipher


---------------------------------------------------------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------------------------------------------------------
# Object Creating
## This is how you create an Object
Create an Object like so. The Variablename depends on what you want but i personaly prefere cp and i will use it in this Wiki to show what this Module does.

                cp = Cipher("Hello World!")

Change the Sentence with

                cp.sentence = "Hello Taco!"

---------------------------------------------------------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------------------------------------------------------
# OUT
## Output for Sentence or Variables
---------------------------------------------------------------------------------------------------------------------------------------------------------
Prints out the current Sentence that gets Encoded or Decoded.

                cp.out_sentence()

---------------------------------------------------------------------------------------------------------------------------------------------------------
Prints out the current Letter-Number List. This shows you exactly which Number belongs to which Letter.

                cp.out_letter_number_list()

The current given List is

    letter_number_list = [[' ', '!', '"', '#', '$', '%', '&', "'", '(', ')', '*', '+', ',', '-', '.', '/', '0', '1',
                           '2', '3', '4', '5', '6', '7', '8', '9', ':', ';', '<', '=', '>', '?', '@', 'A', 'B', 'C',
                           'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U',
                           'V', 'W', 'X', 'Y', 'Z', '[', '\\', ']', '^', '_', '`', 'a', 'b', 'c', 'd', 'e', 'f', 'g',
                           'h', 'i', 'j', 'k', 'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y',
                           'z', '{', '|', '}', '~'],
                          [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25,
                           26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48,
                           49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71,
                           72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94,
                           95]]

---------------------------------------------------------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------------------------------------------------------
# CREATE
## Creates own Variables for more custom ENC and DEC
---------------------------------------------------------------------------------------------------------------------------------------------------------
Creates an own Letter-Number List. The List will be used for switching Letters to Number or Numbers to Letters. Also it will be used to shift a Letter higher (caesar_cipher).
You can use a single String or a List of single Letters. The first letter is alway 1 as the second will be 2. 

                cp.create_letter_number_list("abcdefghijklmnopqrstuvwxyz")

There need to be no specific order for your Letters.

                cp.create_letter_number_list(["t", "r", "a"])

---------------------------------------------------------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------------------------------------------------------
# ENC / DEC
## This are Methods to ENC and DEC
---------------------------------------------------------------------------------------------------------------------------------------------------------
### Letter Number Switch
This Method switches the Letter for the Number that is signed to it in the Letter-Number List.

                cp.enc_letter_to_number()

This Method switches the Numbers back to its Letters. Make sure to use the same Letter-Number List. Otherwise it will not work.

                cp.dec_letter_to_number()
#
#
### Ceasar Cipher
This Method goes up the given Number in the Letter-Number List. If a = 1 and b = 2 and you want to Encode the sentence "a" with the number 1, your sentence is now "b". 

                cp.enc_caesar_cipher(3)

This Method returns the Enc version but make sure to take the same Number and the same Letter-Number List.

                cp.dec_caesar_cipher(3)

You can also use this Methods backwards to first substract that number with DEC and than reverse it back with ENC.
#
#
### Column Cipher
This Methode builds Columns in wich the Letters are reordered
The Sentence "Hello!" with the Columnnumber 3 given as Parameter will be put into the Collomuns.

                |H|e|l|
                |l|o|!|

Now every Column will be saved and added together 

                Column 1 = Hl
                Column 2 = eo
                Column 3 = l!

Your new Sentence look now like that "Hleol!"

                cp.enc_columns(3)

To decode the Sentence put the same Number as Parameter

                cp.enc_columns(3)



