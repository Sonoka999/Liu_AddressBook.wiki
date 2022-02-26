Section A: Description- give a detailed description of how your system works including:

A.1)State of System: a description of what parts are or are not working ---give details. If your system is NOT working and you do not show screenshots of how it is failing and show you have through screen shots tried to insert breakpoints and done debugging you will have points taken off.

Everything is working as intended, even if the implementation was rather rushed. Still, if I had more time, I would probably make the code cleaner (logic is sometimes performed where it shouldn't be). For example, I have to use a list of if statements and a while loop that increments a count multiple times to get user inputs to call a constructor with. Instead of copying and pasting that, I should probably have made a function to be able to reuse that functionality. 

Also, I didn't do unit testing.

A.2)List of Classes: with brief desciption of purpose, discuss any data structures/algorithms used their efficiency in relation to the main operations of our menu - loading, addition, removal, find, listing, saving. Use O(n) terminonlogy where n is the number of entries. 

1. AdressBookApplication
   - main() - prompts user, provides interface to access menu functions
2. menu
   - LoadFromFile - prompts user for filename, then calls AddressBooks init(filename)
   - Addition- reads variable needed to call constructor for Address Entry, then does so, and calls add(userEntry) to add that constructed AddressEntry. As I am using a treemap, I have made the Key all variables concatenated together, to allow for as many duplicates as possible, but not exact duplicates. 
   - Removal - calls AddressBooks remove().
   - Find - calls AddressBook find()
   - Listing - calls AddressBook list()
3. AddressBook - Contains the class varrable, struct, and functions to maintain an addressbook class 
   - TreeMap<String, AddressEntry> addressEntryList - I wanted to use the map funcctionality for easier searching, but I wound up setting it up so that the keys were generated based on first and last name to allow for duplicates. This meant that I wound up just using linear search for everything anyways, and probably should have just used a list.
   - list - lists all entries. O(n).
   - add - adds an address entry to the address book. O(1).
   - init - takes a filename, and then scans that file, populating the address book with the entries within the file. O(1) for each insertion.
   - remove - asks for the user to input a  FULL last name, then searches the addressbook for that name. Gives user all FULL matches found. Linear search. O(n).
   - find - finds all entries with the FULL last name. Linear search, O(n).
4. AddressEnry
   - mainly contains class variables and getters/setters/constructors.
 