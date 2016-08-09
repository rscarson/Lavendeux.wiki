### Building Lavendeux
    
    make windows_binaries

Lavendeux is designed to build with mingw. It also requires flex, and bison.

The ./bin directory will have an installer, and lavendeux.zip

### Building with extensions
Make sure that PYTHON_DIR at the top of the makefile points to a valid python install!

You will also need to [build libpython27.a](https://rnsharp.wordpress.com/2011/12/02/how-to-create-a-python-extension-with-mingw/) and place it in mingw's library path.

You can build without extensions by uncommenting NO_EXTENSIONS=1 at the top of the makefile