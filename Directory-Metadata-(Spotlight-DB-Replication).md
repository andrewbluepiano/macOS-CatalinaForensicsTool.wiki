# Directory Metadata (Spotlight DB Replication)

#### Dependencies: 
By Andrew Afonso: subScripts/getEverything.scpt

#### Overview:
Spotlight is the indexing system on macOS that indexes the metadata of the contents of all disks on the system (excluding file formats not native to macOS, and SMB volumes). Metadata on macOS is generated, stored, and maintained by the Metadata Server, which records it to the spotlight indices. The spotlight index database would be an incredibly useful piece of information in a forensic investigation, unfortunately there is no verified instance of anyone ever being able to reverse engineer the databases encryption.

#### Method Implementation:
Fortunately, there is a command line tool that allows you to view the metadata information for an individual file or folder, the ‘mdls’ command. The result is a set of keys and values containing the metadata information. This command is the forensic communities accepted method of retrieving metadata from items in lieu of being able to access spotlights database. But implementation of this command to create a semi-organized output for a given folder or file is extremely difficult, due to several roadblocks in the logical implementation of the tool, which is to recursively apply it to a given folder, and store the keys and values for the metadata to a single relational file.
  
 1. First, getting a list of the paths of all items in a folder, and its subdirectories.
- Using ‘ls’ would require additional text parsing, and lots of iteration, and is simply not a reasonable approach
- AppleScript can call methods from specific applications using terminology such as: ​tell   "Finder"​ t​ o get​ ​the​ entire contents ​of
unfortunately, while this does accomplish an ideal result of getting a list of folder and file items (objects), this method is extremely inefficient time wise, and from the comparative tests in link 2, we see that that method is also not feasible.
- The same link (2) shows that it is possible to accomplish
the same task in around 0.05th the time by telling the
application “System Events” to do a series of recursive
calls. This is where another problem comes in,
AppleScript defines one application under its “current application” value, which comes into play during the parsing. Without getting too in depth, this means that the directory mapping must be loaded as an external AppleScript module, which can operate with a seperate “current application” to achieve a quick recursive directory mapping.
- This is also valuable to anyone forking the project, as recursive folder mapping allows for easy application of additional operations on files and folders.
2. The next difficulty is getting the mdls output, which is clearly a dictionary, into any manageable dictionary object. For those familiar with the macOS filesystem, the .plist file format is standard for recording key value pairs of information. The man pages for mdls don’t reveal it, but mdls has the option to add the -plist flag to output the information to a .plist file. Seems like problem solved, but for a small folder with 100 text files, that would generate 100 different .plist files, and would require either using a specialty GUI to save the relation between the original filename and the output metadata plist file, or some other method.
- The ideal solution is to have a single plist file, that contains separate entries with the item name as a key, and the value being the metadata dictionary. Unfortunately, there is seemingly no documented method online for how to import a plist file into another plist file as a value for a key.
- But a bit of digging through the man page indices reveals that there is a plist manipulation command line tool in macOS that is not well advertised, PlistBuddy (/usr/libexec/PlistBuddy). Its man page shows two options that seem like they may be exactly what we are looking for:
• Merge file [entry]: Adds the contents of plist file to entry.
• Import entry file: Creates or sets entry to the contents of file.
 ​ application ​
  ​ myFolder

- Unfortunately beyond the option description, the tools usage description is extremely vague. Designed to run in an interactive shell, it does contain a strictly command mode using the -c flag, but there are only 6 usage examples of the tool in the man page, none of which use the -c flag. Digging online will return similarly sparse examples for using the flag.
- Through trial and error, it turns out it is possible to use PlistBuddy to import a plist file as a value for a key, through a series of multiple calls. This is the final part of the puzzle of how to replicate the spotlight database for a given folder or file.

#### AppleScript Method Name: 
getMetaData

#### Method Operation:
1. Get list of paths of all objects in a folder recursively.
2. Create a plist for storage of all metadata. metadata.plist
3. Iterate over the list of paths. Set a equal to index of path in list. With each path.
    a. Create a temporary plist file that contains the contents of the items metadata using the command:
        • mdls <path to file> -plist /tmp.plist
    b. Use PlistBuddy to import /tmp.plist as a value in metadata.plist
        i. Create a key in metadata.plist with the value of a, as to avoid issues from duplicate filenames.
            • /usr/libexec/PlistBuddy -c "Add :<value of a> dict" metadata.plist
        ii. As the metadata does not include the full disk path of each item, add that manually as a value in the dictionary at ‘a’ for a key named “FilePath”.
            • /usr/libexec/PlistBuddy -c "Add :<value of a>:FilePath string <full path>" metadata.plist
        iii. Finally, merge the metadata dictionary contained in tmp.plist into key ‘a’ of metadata.plist
            • /usr/libexec/PlistBuddy -c "Merge tmp.plist :<value of a> " metadata.plist

#### Information Contained in this Report:
All parsable metadata via the ‘mdls’ command for all accessible items in the selected directory, or for the selected file.

#### Example Output:
![MetaData Backup Example Output](https://i.imgur.com/SC4Mv0p.png)