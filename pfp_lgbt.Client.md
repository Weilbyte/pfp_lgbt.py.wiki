## pfp_lgbt.Client
```py
class Client(object):
 |  Client(host='https://api.pfp.lgbt/v3', user_agent='pfp_lgbt.py/0.1.0', key=None)
```

Object for the API Wrapper client.

**Arguments:**
* `host` *str, optional* - Base URL of the API Host. Defaults to 'https://api.pfp.lgbt/v3'.
* `user-agent` *str, optional* - User-Agent to send the requests with. Defaults to 'pfp_lgbt.py/0.1.0'.
* `key` *string, optional* - API Key, not yet used - serving just as a placeholder. Defaults to None.

### close 
```py 
 | close()
```

Closes the aiohttp Client Session. Asynchronous. 

### flags
```py
 | flags()
```
Retrieve all available flags. Asynchronous.

**Returns:**
* `list` - List of all available flags, as `pfp_lgbt.Flag` classes 

### icon
```py
 | icon(flag)
```

Retrieves icon for a specific Flag.

**Arguments:**
* `flag` *pfp_lgbt.Flag* - The Flag to retrieve the icon for.

**Returns:**
* `string` - The icon URL.

### iconBytes
```py
 | iconBytes(flag)
```

Retrieves the icon for a specific Flag in bytes. Asynchronous.

**Arguments:**
* `flag` *pfp_lgbt.Flag* - The Flag to retrieve the icon for.

**Returns:**
* `bytes` - Flag icon in bytes.

### imageStatic
```py
 | imageStatic(image, itype, istyle, flag, iformat='png', output_file=None)
```

Generates a static pride image from the API. Asynchronous.

**Arguments:**
* `image` *string* - The bytes, URL link or path of the input image.
* `itype` *string* - The output image type. Can be 'circle', 'overlay', 'square' or 'background'.
* `istyle` *string* - The output image style. Can be either 'solid' or 'gradient'.
* `flag` *pfp_lgbt.Flag* - The Flag to create the image with.
* `iformat` *str, optional* - The output image format. Can be either 'png' or 'jpg'. Defaults to 'png'.
* `output_file` *string, optional* - If not None, the output image will also be created under this path. Defaults to None.

**Raises:**
* `ValueError` - Wrong values inserted for `itype`, `istyle` or `iformat`.
* `ConvertImageError` - Provided string is not an URL link, bytes, nor local file path to image.
* `UnsupportedMIMEError` - Content-Type/MIME is either not present or not one of supported types.

**Returns:**
* `bytes` - The output image in bytes.

### imageAnimated
```py
 | imageAnimated(image, itype, flag, output_file=None)
```

Generates an animated pride image from the API. Asynchronous.

**Arguments:**
* `image` *string* - The bytes, URL link or path of the input image.
* `itype` *string* - The output image type. Can be either 'circle' or 'square'.
* `flag` *pfp_lgbt.Flag* - The Flag to create the image with.
* `output_file` *string, optional* - If not None, the output image will also be created under this path. Defaults to None.

**Raises:**
* `ValueError` - Wrong values inserted for `itype`.
* `ConvertImageError` - Provided string is not an URL link, bytes, nor local file path to image.
* `UnsupportedMIMEError` - Content-Type/MIME is either not present or not one of supported types.

**Returns:**
* `bytes` - The output image in bytes.
