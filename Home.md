Welcome to the 42_libft wiki!

# Link Collection

## Makefile: Documentation for ar (with flags)
https://www.mkssoftware.com/docs/man1/ar.1.asp

## About free-ing objects after malloc:
https://cwe.mitre.org/data/definitions/416.html

## NULL-ing pointers:
Setting unused pointers to NULL is a defensive style, protecting against dangling pointer bugs. If a dangling pointer is accessed after it is freed, you may read or overwrite random memory. If a null pointer is accessed, you get an immediate crash on most systems, telling you right away what the error is.
For local variables, it may be a little bit pointless if it is "obvious" that the pointer isn't accessed anymore after being freed, so this style is more appropriate for member data and global variables. Even for local variables, it may be a good approach if the function continues after the memory is released.
To complete the style, you should also initialize pointers to NULL before they get assigned a true pointer value.

Aus <https://stackoverflow.com/questions/1025589/setting-variable-to-null-after-free>

## How does free() affect the memory address on the heap?
https://stackoverflow.com/questions/52951210/how-does-free-affect-the-memory-address-on-the-heap

## Strntrim:
An empty string has a single element, the null character, '\0'. That’s still a character, and the string has a length of zero, but it’s not the same as a null string, which has no characters at all.

Aus <https://c-for-dummies.com/blog/?p=2641> 

## Linked List Operations: Traverse, Insert and Delete
https://www.programiz.com/dsa/linked-list-operations

## Video on linked lists basics:
Understanding and implementing a Linked List in C and Java


## Link Lists and void * (void pointers): How to build a structure to get the content type
https://stackoverflow.com/questions/17459190/linked-list-using-void-pointers

## Null vs Empty Strings
https://c-for-dummies.com/blog/?p=2641

## Gcc flags -c and -o
https://stackoverflow.com/questions/43164707/whats-the-meaning-of-gcc-c-and-gcc-o

## ft_memset:
https://stackoverflow.com/questions/17288859/using-memset-for-integer-array-in-c
https://www.tutorialspoint.com/c_standard_library/c_function_memset.htm
https://www.geeksforgeeks.org/memset-c-example/
https://www.proggen.org/doku.php?id=c:lib:string:memset

## ft_calloc:
https://stackoverflow.com/questions/64428555/calloc-implementation

## Advanced Makefile Stuff
### General usage of shell commands in makefils:
https://stackoverflow.com/questions/10024279/how-to-use-shell-commands-in-makefile

### Implicit variables
https://www.gnu.org/software/make/manual/html_node/Implicit-Variables.html  

## Target rules
https://stackoverflow.com/questions/9233447/what-is-the-makefile-target-c-o-for  

### Awk command:
https://www.cyberciti.biz/faq/how-to-print-filename-with-awk-on-linux-unix/
https://stackoverflow.com/questions/11106588/use-awk-to-extract-row-records-contain-specific-word

### Grep command:
https://askubuntu.com/questions/777379/how-to-use-grep-on-all-files-non-recursively-in-a-directory

### Using different header and source directories:
https://stackoverflow.com/questions/30573481/how-to-write-a-makefile-with-separate-source-and-header-directories

### Checking for empty directory
https://unix.stackexchange.com/questions/202243/how-to-check-directory-is-empty
https://linux.die.net/man/1/grep

## Testers:
Libft Unit Tester:
alelievr/libft-unit-test (github.com)

Ft_split tester
Tobi tester
Striker-89/42_libft_Tobi-tester: The famous Tobi-tester from our Core @ Wolfsburg 2021 (github.com)

Libft tester
Libft warmachine
