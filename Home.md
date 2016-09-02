# Documentation
## ImageWriter(source, target)
Returns an ImageWriter Object
### Parameters: 
* **source** - The path to the PNG Image you want to hide your data in 
* **target** - The path to the resulting PNG picture

### Returns:
* **ImageWriter Object**


## ImageWriter.write_file(src_path, key="")
Encrypts and hides a file
### Parameters:
* **src_path** - The path of file you want to hide
* **key** - Password for encryption, optional

### Returns:
* **_None_**

### Raises:
* **IOError** - If either the src_path or the previously specified source does not exist
* **IndexError** - If the Image, you want to hide your data in, is too small

##ImageWriter.delete_msg()
Deletes the message in the previously specified target file
###Returns: 
* **None**

###Raises:
* **IOError** - If the target file doesn't exist


