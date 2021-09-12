ScriptWriter files (or SW files) are the way that the program saves the data to a file.

# Content
Each line in the file represents a line in the actual script. The line is build from a Type declaration, which is followed by the line's content.

These are the allowed types:
* `N`: Name line
* `T`: Text line
* `A`: Action line
* `C`: (Camera)cut line
* `L`: Location line

A line may look like this:
```
T: Well, one can't have everyting
```