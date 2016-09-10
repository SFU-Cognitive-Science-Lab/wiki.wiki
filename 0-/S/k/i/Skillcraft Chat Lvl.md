[[File:OpenFrequencyMar14.jpg]]

[[File:ClosingFrequencyMar14.jpg]]



==Semantic Orientation==

Goal: We would like to investigate how positive or negative interactions with opponent players, specifically in chat, affect performance, learning, and training patterns in longitudinal games.  

Methods: If we input a body of text into Dr. Taboada's Semantic Orientation Calculator, it will calculate a sentiment value for each word and sentence.  The SO-CAL has a dictionary of possible input words and the sentiment value of each word.  The context of each word contributes to the sentiment value of the sentence that it's a part of.  To adapt the SO-CAL for chat purposes, we would have to add Starcraft-specific terminology, gaming terminology, and chat abbreviations into the dictionary.  


===How to Run SO-CAL:===

see README.txt file
 Pre-processing: 
-Dictionary:
-
Usage:
-Python: 
I/O
-

Files:
SO_Run.py
SO_Mrun.y
SO_group.py




You need these files:

SO_CAL_V1.1_new > preprocess_new.sh

StarChat_junk > preprocess > RawChatFilesToBeProcessed


How to Run:

First, delete StarChat_junk > processed-SO or error will occur.


Type these commands into terminal:

cd ~/Desktop/SO_CAL_V1.1_new

sh preprocess_new.sh ~/Desktop/StarChat_junk/preprocess ~/Desktop/StarChat_junk/processed


2 folders will be created

StarChat_junk > processed

StarChat_junk > processed-SO


SO by sentence is stored in StarChat_junk > processed-SO > output.txt




===Coding Week 1: Identify Terminology===

The Starcraft data dictionary is a list of all the unique words that occur in the BettySuperMasterCleanChatLevel, and their frequency count.  Maida and I (Betty) have read through the dictionary, and if a word is one of the following categories, the word is copied and pasted into a seperate page of the excel spreadsheet:

1. emoticon --> Smileys

2. profanity --> Profanity

3. words that are contractions like "cant" (can't), "wouldn't", "imma" (I'm going to) --> Apostrophes 

4. words with lots of repeated letters, as if people were holding down a key for an extended period of time --> Intensity

5. words where it is apparent in the game context that it isn't English --> Foreign words

6. words with * --> Asterix

7. Starcraft-specific and gaming-specific terminology --> Terminology

For words that are abbreviations in the dictionary, the long form is typed in column C.  For words that are spelling mistakes in the dictionary, the correct form is also typed in column C.  



====Notes for Coders====


The part of the dictionary that we're concerned with at the moment is the Dictionary, Profanity, and Terminology pages.  

Coders: 

1. Read through the Dictionary.  If you see a word that you feel should be in the Profanity or Terminology pages, check whether it has been included in those pages already, or not.  

2. If the word is already included, that's great.  

3. If the word is NOT in those pages yet, search for the word in SQL and check the context.  If you still think the word belongs on one of the pages, add it to the very BOTTOM of the page.  (ex. Don't try to insert it into the current list alphabetically.)  Feel free to tell Betty she was being careless.  :P

4. Last, read through the completed Profanity and SC2-specific Terminology pages to see if there is any words that you feel should not be included.  Highlight/bold/mark the terms so we can discuss it when we meet.   



===Coding Week 2: Semantic Orientation===






==Conversation Analysis==

Notes on Susan Herring papers: https://docs.google.com/document/d/1JQKvL_QaIl3U2kEr5zsjsUzs70pGlIeavA4E0tezoHQ/edit?usp=sharing