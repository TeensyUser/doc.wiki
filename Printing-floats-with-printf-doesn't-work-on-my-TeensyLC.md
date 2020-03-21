The code required for the printf type of functions gets very large when you use floating point numbers. If you set the optimize option to 'Smallest Code', the linker uses a reduced sets of standard libraries which do not implement printf for floats. (This is true for all Teensies, not only LC) 

- **Note:** TeensyLC uses 'Smallest Code' as default.
- Corresponding [forum post](https://forum.pjrc.com/threads/59851-Problem-with-compiler-optimisatioon-and-sprintf?p=231902#post231902)

[[Back to FAQ|FAQ]]