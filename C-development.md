**TODO: work in progress**

# Return values

Most of the API functions return 1 if successful or -1 on error.

The close function is an exception since it returns 0 if successful or -1 on error.

More details about the return values for each API function can be found in [libmodi.h](https://github.com/libyal/libmodi/blob/main/include/libmodi.h.in)

# Examples

The following examples require the following headers to be included:
```
#include <stdlib.h>
#include <stdio.h>

#include <libmodi.h>
```

## handle structure

### Allocate handle structure

```
libmodi_error_t *error = NULL;
libmodi_handle_t *handle = NULL;

if( libmodi_handle_initialize(&handle, &error) != 1 )
{
    fprintf(stderr, "Unable to initialize handle.\n");

    libmodi_error_free(&error);

    exit(EXIT_FAILURE);
}
```

When calling the libmodi_handle_initialize function the handle argument must refer to NULL to allocate and initialize a handle structure.
The error argument is optional and can be NULL.

The function will return 1 if successful or -1 on error. On error an the library creates an error structure except if error is NULL e.g.
```
libmodi_handle_initialize(&handle, NULL);
```

The error structure must be freed by calling the libmodi_error_free function.

### Free handle structure

```
if( libmodi_handle_free(&handle, &error) != 1 )
{
    fprintf(stderr, "Unable to free handle.\n");

    libmodi_error_free(&error);

    exit(EXIT_FAILURE);
}
```

The function will return 1 if successful or -1 on error.
File is set to NULL.
The function will also close the handle if it was opened.

### Open handle

```
filename = "image.sparseimage";

if( libmodi_handle_open(handle, filename, LIBMODI_OPEN_READ, &error) != 1 )
{
    fprintf(stderr, "Unable to open handle.\n" );

    libmodi_handle_free(&handle, NULL);
    libmodi_error_free(&error);

    exit(EXIT_FAILURE);
}
```

libmodi provides both narrow and wide character string functions for filenames.
The wide character equivalent of the open function is libmodi_handle_open_wide.
By default libmodi will only enable wide character string support on Windows since other operating systems have build-in support for UTF-8 narrow character strings.

To compile with wide character support add --enable-wide-character-type=yes to configure, e.g.:
```
./configure --enable-wide-character-type=yes
```

Or on Windows define WINAPI and either ``` _UNICODE ``` or ``` UNICODE ```

When wide character string support is enabled LIBMODI_HAVE_WIDE_CHARACTER_TYPE is defined in <libmodi/features.h>

### Open handle using a file-like object

**TODO describe**

libmodi allows to be compiled with file-like object support using libbfio.
The libmodi configure script will automatically detect if a compatible version of libbfio is available.

When libbfio is support is enabled LIBMODI_HAVE_BFIO is defined in <libmodi/features.h>

### Close handle

```
if( libmodi_handle_close(handle, &error) != 0 )
{
    fprintf(stderr, "Unable to close handle.\n" );

    libmodi_handle_free(&handle, NULL);
    libmodi_error_free(&error);

    exit(EXIT_FAILURE);
}
```


## Also see

* libmodi.h
* man 3 libmodi

