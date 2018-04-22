# MTH 312 - Pedagogical Vigenère Cipher - Final Report
## Team Members: Gloire Rubambiza, Tom Novakoski, Colin Smith, Wesley Guthrie
## 1. Introduction
The Vigenère cipher, developed by Blaise de Vigenère in the 1523, is a poly-alphabetic cryptographic system that relies on a secret key shared by a sender a receiver. The secret key determines the cipher alphabets to be used when encrypting and decrypting messages. Despite its promise of security against people not schooled in cryptanalysis, the system was not widely adopted in its infancy in the 16th century mostly due to its complexity. In this project, we are reaching out to the public to provide them with a basic understanding of the Vigenère cipher. 

## 2. Public Service Project
Because the general public uses applications on their smartphones and desktops on a daily basis, we explored that space to achieve our goal of introducing them to the Vigenère cipher. Specifically, we built a Java program that a user can launch and easily step through to learn about the encryption and decryption process of the Vigenère cipher. 
The program features a simple graphical user interface, as shown in Fig. 1, that illustrates the steps involved in selecting a cipher alphabet, using the key and enciphering a single letter or an entire string.

![](https://github.com/rubambig/vigenere_psa/blob/master/docs/Sample_Program_Run_GUI.PNG)
*Fig. 1. Sample program run*
## 3. Design Documentation  

### 3.1. Model   
The model is the main engine of the program. The GUI, mentioned in the next section, calls to this part of the program with the specific desired actions. This will run the specific functions such as encrypting and decrypting the desired string with the key, generating the Vigenère board in memory, and notifying the GUI which rows and columns to highlight when showing the user how each cipher character, or clear text character, is selected. The user does not interact with the model directly. It will only be interacted with through the GUI as the model does not provide user friendly feedback.
 
### 3.2. Graphical User Interface (GUI)  
The GUI design was inspired by a previous project in Operating Systems where, like our character by character encipherment, stepping through memory references one by one was key to ensure the user understands the inner workings of the system. That is, the user can observe changes in different components of the system at the press of a button. To display the changes, we divided the user interface into three distinct panels : the top panel for displaying user input and system output, the central panel for highlighting the intersection of the selected cipher alphabet and plain text letter row, and the bottom panel for taking user input and commands.  With our pedagogical Vigenère cipher, the visual component is central to attracting users with no background in cryptography. 

## 4. Collaboration Space  
The source code and project documentation are hosted on [GitHub](https://github.com/rubambig/vigenere_psa/). GitHub was the tool of choice because the majority of our team already has experience developing applications synchronously. In other words, we were able to develop modular components such as the GUI and logic synchronously through project “branches” on GitHub. Eventually, we merged the branches after testing individual components into the final product. In addition to synchronous development, we utilized GitHub because it provides wiki space for each project that supports markdown. This facilitates developing organized and centralized reports. 

## 5. Conclusion  
Although the Vigenère cipher is no longer a secure method of encryption, our goal with creating this application is to show users the fundamentals of a once thought unbreakable cipher. With the use of the GUI interfacing with an engine, the program streamlines the learning curve with the cipher. It is our hope that showing how the Vigenèrecipher works will spark a curiosity within our users to further seek out more modern and secure forms of encryption. 

