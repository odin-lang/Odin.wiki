## Basic layout

You can have single-file projects by just making a file with a `main` procedure, and passing that to `odin build`.

For larger projects, you can have this structure:
```bash
project/
  src/
    stuff.odin
    main.odin # has your `main` procedure
```

You can then build with:
```bash
# from within 'project'
odin build src -out:my_project_name # creates 'project/my_project_name.exe'
```

Packages in Odin are just directories. You can build a package or a single-file. A package consists of all the `.odin` files in the directory.

The `package ...` line at the top of each file should ideally be the same as the directory name - though for `src`, you  
can use `package main` or whatever you'd like.

// TODO: Remark about the situations where a package name can differ from the directory name, if that's realistically possible.

## Vendoring external packages

You can vendor other packages that your project uses into a folder within your project; `project/vendor` for example.  

You can then either import them with relative-paths (e.g `import "../vendor/stuff"`) (`import ...` lines are relative to the file your importing _from_), or you can use a collection:
```bash
# from within 'project'
odin build src -out:my_exe -collection:vendor=vendor
```

Then, if you need to use someone else's package -- say a package called `png`, you'd copy it into `vendor`:
```bash
project/
  vendor/
    png/
      png.odin
  src/
    main.odin
```

`main.odin` could then import it with `import "vendor:stuff"`