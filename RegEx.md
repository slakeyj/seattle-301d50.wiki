### RegEx
* Regex is used to extract information from any text by searching for matches of a certain pattern.
* The great thing about it is that it can be used in almost all languages.
* It’s useful for data validation, data scraping, string parsing, and string replacement.
* Some basic examples of using RegEx:
  * ^The - will give you the match of any string beginning with The
  * end$ - will give you the end of a string ending with the word "end"
  * ^word$ - will give you an exact match of the string "word"
  * hello - will give you any string that contains the word "hello"
* Some more advanced examples of RegEx uses:
  * \babc\b -  This performs a whole words only search.  The \b means it will not add any other characters to the word that it may be surrounded by.
  * d(?=r) - matches a ‘d’ only if it is followed by an ‘r’, but it will not include the ‘r’ n its match.

This is only a very small sample of the many ways you can use regex to search for text.

Source: https://medium.com/factory-mind/regex-tutorial-a-simple-cheatsheet-by-examples-649dc1c3f285
