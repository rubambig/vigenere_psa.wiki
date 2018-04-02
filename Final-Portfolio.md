# Contents
- [Self Assessment](https://github.com/rubambig/vigenere_psa/wiki/Final-Portfolio#self-assessment)

- [Reading Assignments](https://github.com/rubambig/vigenere_psa/wiki/Final-Portfolio#reading-assignments)

- [Writing Assignments](https://github.com/rubambig/vigenere_psa/wiki/Final-Portfolio#writing-assignments)

- [In-Class Assessments](https://github.com/rubambig/vigenere_psa/wiki/Final-Portfolio#assessments)

- [Semester Group Project](https://github.com/rubambig/vigenere_psa/wiki/Final-Portfolio#semester-group-project)

## Self Assessment

## Reading Assignments
### Introduction

1. What are Singh's goals in writing this book?

**=> Singh’s goals in writing the book are to give a timeline to the evolution of codes and to prove the relevance of cryptography today.** 

2. Why is (strong) encryption important today?

**=> Strong encryption is important now more than ever because of our overwhelming reliance on interceptable forms of communication such as emails and the Internet economy.**

3. On page xv, Singh states that "... the public's growing demand for cryptography conflicts with the needs of law enforcement and national security." Do you think this is true? In what ways does it conflict? In particular, does strong encryption make law enforcement harder than it was before electronic communication (and thus wire taps) were possible?

**=> To a certain extent, it is true. Case in point, the U.S government asking Apple for a backdoor into their software to unlock a dead terrorist’s phone. The conflict mostly stems from people distrusting law enforcement i.e. suspicion that officers have backdoors into their private data. In my humble opinion, strong encryption does not make law enforcement harder. On the contrary, it makes it easier for law enforcement officers to have centralized and encrypted systems/databases to help them do their jobs more efficiently. Additionally, government agencies pour a lot of money into encryption research to (secretly) undermine the public’s demand for privacy.**

4. What is the difference between a code and a cipher?

**=> A code is a replacement of a word or phrase by another word, symbol or number whereas a cipher replaces letters in a word by other letters.**

[Back to table of contents](https://github.com/rubambig/vigenere_psa/wiki/Final-Portfolio#contents)

### The Cipher of Mary Queen of Scots

1. What were some reasons Queen Elizabeth might not have wanted to execute Mary?

**=> Queen Elizabeth might not have wanted to execute Mary because she was her cousin. More importantly, Mary was the Queen of Scots, for killing Mary would set an undesirable precedent she was the head of another state.**

2. What is steganography and how does it differ from cryptography?

**=> Steganography involves discreet communication through hiding the existence of a message. It differs from cryptography because the latter hides the meaning of a message. Cryptography is, for the most part, immune to message interception whereas steganography is not.**

3. What is the difference between a transposition cipher and a substitution cipher?

**=> The difference between a transposition and substitution cipher is that the former keeps the identity of the letters and shuffles their positions in a message whereas the latter obscures the identity of the letters while keeping their positions intact in a message.**

4. What is a scytale and how is it used?

**=> A scytale is a wooden staff that was utilized by Spartans as the first military cryptographic device. By laying strips of leather on the scytale and writing a message on it, a sender can cipher a message that only a receiver with a scytale of a similar diameter may be able to decipher. Individually, the strips of letter contain meaningless letters.** 

5. Singh discusses the Kama-Sutra and mlecchita-vikalpā. Why might this "art" have been more important for women than for men?

**=> It might have been more important because there might have been repercussions for women with secret liaisons in case their patriarchal figure, be they husband or father, found out about said liaisons.** 
 

6. What is the Caesar cipher?

**=> The Caesar cipher substitutes letters from plain text with letters from a cipher alphabet that have been shifted one or more positions down the regular alphabet i.e. A for D, B for and E and so on.** 

7. Discuss the role of a secret key in cryptography.

**=> The role of a secret key in cryptography is to establish a specific way to use a general encryption algorithm. For instance, in the case of a substitution cipher, the secret key would determine the cipher alphabet to be used.** 

8. Compare and contrast the atbash cipher and the Caesar cipher.

**=> Both ciphers are ancient and based on substitution of letters. The atbash cipher replaces a letter based on its relative position to the end of the alphabet whereas the Caesar cipher replaces a letter based on a secret key that defines the cipher alphabet.**

9. What are nulls?

**=> Nulls are symbols or letters in a deciphered message that are not substitutes for any letters, but rather meaningless noise to throw off anyone trying to decipher the message that is not the intended recipient.**
 
10. Discuss the relative merits of ciphers, codes (and codebooks), and nomenclators.

**=> Nomenclators build off the separate complexities of ciphers and codewords by combining them into a single codebook whose encryption relies on ciphering the majority of the message and sprinkling codewords. Codes and ciphers are secure on their own merits. However, the summation of the two into nomenclators is no more secure than codes and ciphers individually. In other words, nomenclators are vulnerable to frequency analysis and context analysis, so to speak, just as ciphers and codewords are, respectively.**

11. Discuss the role of "social engineering" in the unmasking of the Babington plot. In particular, do you think Gifford or Phelippes played the more important role?

**=> The naiveté of Babington and Mary in their communications made them vulnerable to social engineering. Walsingham knew Queen of Scots would not rest until she regained some, if not all, of her power. Therefore, he used the human resources at his disposal to unfold the assassination plot. The Principal Secretary used Gifford because he knew Mary would trust a fellow Catholic. In other words, Gifford was used to gain Mary’s trust and make her sign her death warrant. In my opinion, Gifford played the more important role because, without his Catholic background, cunning courier skills, and double agency, Mary would not have begun the communication with Babington that led to her death.**

[Back to table of contents](https://github.com/rubambig/vigenere_psa/wiki/Final-Portfolio#contents)

### Le Chiffre Indéchiffrable

**1. Important information**
Fact: The effort required to implement the Vigenere cipher discouraged many people from employing it whereas monoalphabetic was quick and easy to use and impregnable by people not schooled in cryptanalysis

**Fact:** The main two advantages of the Vigenere cipher is that it’s impregnable to frequency analysis and it has a great number of keys. Yet, it was neglected for almost two centuries. The sheer volume of letters to be processed made the Vigenere cipher almost useless.

**Fact:** The homophonic cipher is a type of monoalphabetic cipher because each symbol can only a substitute for one letter. 

**Fact:** Bazeries was the cryptanalyst that broke the Great Cipher and revealed, after two centuries of mystery, the secrets of King Louis XVI.

**Fact:** Although they sound fictional, the evidence in support of the authenticity of the Beale papers is compelling. 

**Reflection:** I think the advantages of the Vigenere cipher and the trade-offs developed is the overlying theme of the chapter because all the alternatives mentioned later in the chapter attempt to reduce complexity in exchange for less security.  

**2. Questioning**

**Answered question:** How does the numbering of different letters relate to its sound? We can think of all the substitutes for the letter as representing the sound of the letter in the ciphertext. 

**Unanswered question:** How was the postal office not able to realize that the Black Chambers were somewhat compromising their business? 

**Unanswered question:** What does Babbage mean by “I wish to God these calculations had been executed by steam!”? 
 
**3. Connection** 

- Based on our discussion of the introduction and reading this chapter, it seems the public need for privacy dates to the days of Morse code when people were asking for a good cipher to ensure privacy in their communications handled by Morse operators.  
- The author mentioned in the introduction that the NSA might already know secrets on how to break all current ciphers. It is likely the practice was common in the times of Babbage as well, because the author suggests Babbage did not publish his technique to help Britain gain an advantage in wars for decades.  

=> The above connections clarified the text because they relate the chapter to previous readings and one of our objectives for the class: discussing the ever-increasing role of cryptography and privacy in our daily lives.

[Back to table of contents](https://github.com/rubambig/vigenere_psa/wiki/Final-Portfolio#contents)

### The Mechanization of Secrecy

**1. Important information**

**Fact:** Guglielmo Marconi, an Italian physicist,  invented radio and sent the first transatlantic radio transmission in December of 1901.

**Fact:** The ADFGVX cipher was developed by the Germans and cracked by the French because the sheer volume of radio traffic required strong cryptanalysis to stay ahead of the enemy during the Great War. 

**Fact:**  The one time pad cipher was invented in response to the insecurity of the modified Vigenere cipher that uses a key that is as long as a message itself. 

**Fact:** The cipher disk is a mechanized version of the Vigenere cipher.

**Reflection:** The Great War was a challenging time for code makers because any new ciphers were eventually broken. The advent of radio made matters worse because radio communications could be intercepted by enemies easily. I think the eventual success of the Enigma machine was spurred on by the Allies arrogance and underestimation of Germany because the Allies’ cryptanalysis bureaus had broken the Zimmerman note and changed the course of history. The interception and cracking of the Zimmerman telegram is a prime example of social engineering to make Mexico look like the incapable party when Germany could not deduce that  their ciphers had been broken by the Allies.

**2. Questioning**

**Answered question:** Why was the one time pad not adopted widely? There would have to be plenty of random keys generated for each message and the army alone sent hundreds, if not thousands, of messages each day. 

**Unanswered question:**  What cipher was used to encrypt the Zimmerman note? 

**Unanswered question:** What did the Kaiser title mean in Germany during the Great War?

**3. Connection**
- In high school history classes, we were told of the impact of the Zimmerman note on the Great War. However, there was no mention of cryptography and cipher bureaus playing critical roles as well. The book finally answers my question of “couldn’t Germany have encrypted the telegram before sending it?”
- The technique used by the French to learn a Morse operator’s “fist” sounds like the modern equivalent of using data mining to learn a competitor’s secrets or user’s behavior patterns. Nowadays, this is critical info that drives business decisions. 

=> The connections made are helpful in putting a cryptographic view point on the Zimmerman note based on what I already knew from history classes. 

[Back to table of contents](https://github.com/rubambig/vigenere_psa/wiki/Final-Portfolio#contents)

## Writing Assignments
### Ada Lovelace : An Analysis of the Life of the Earliest Computer Programmer
### Facebook/Twitter Prediction Response
### Unbreakable Typex
### Proximity Based Beacon Technology

## Assessments
### In-Class Assessment 1
#### Assessment 1 - Initial Work
#### Assessment 1 - Reflection
#### Assessment 1 - Revision

### In-Class Assessment 2
#### Assessment 2 - Initial Work
#### Assessment 2 - Reflection
#### Assessment 2 - Revision

### In-Class Assessment 3
#### Assessment 3 - Initial Work
#### Assessment 3 - Reflection


### In-Class Assessment 4
#### Assessment 4 - Initial Work
#### Assessment 4 - Reflection
#### Assessment 4 - Revision

## Semester Group Project
## [Project Proposal](https://github.com/rubambig/vigenere_psa/tree/portfolio/docs/MTH-312-Semester-Project-Proposal.pdf)
## Project Source Code
## Project Final Report


