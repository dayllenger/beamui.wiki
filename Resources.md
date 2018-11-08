When your application uses custom resources, you can embed them into executable and/or specify external resource directory(s). Let's assume you have a folder `res` in your project, where you store assets - images, style sheets, i18n files, etc.

## Embedding

First of all, the app must be capable to import files. D language compiler allows to do it only from paths, explicitly specified in a command line switch. DUB has `stringImportPaths` option for this purpose, so to enable import add the following line to your dub.json configuration:
```json
"stringImportPaths": ["res"],
```
or, if you use dub.sdl:
```D
stringImportPaths "res"
```

Next, there must be a UTF-8 text file named, for example, `resource.list`, that lists assets to import. It may look like:
```
# line starting with # is a comment
i18n/de.mo
i18n/es.mo
i18n/fr.mo
i18n/ru.mo
icons/mdpi/filter.png
icons/mdpi/search.png
icons/mdpi/settings.png
icons/hdpi/filter.png
icons/hdpi/search.png
icons/hdpi/settings.png
icons/xhdpi/filter.png
icons/xhdpi/search.png
icons/xhdpi/settings.png
images/noise/grid_noise.png
themes/custom.css
```

The following bash command may be useful to automatically list all files from the directory:
```sh
find ./*/ -type f | sort > resources.list
```

Finally, embed listed resources into the app with this line of code:
```D
resourceList.embed!"resources.list";
```

## Adding external directories

As well you can specify list of external directories to load resources from:
```D
// resource directory search paths
string[] resourceDirs = [
    appendPath(exePath, "res/"), // where the executable located
    appendPath(exePath, "../res/"), // at the dub project directory
];
// setup resource directories - will use only existing
platform.resourceDirs = resourceDirs;
```

## Using resources in the application

Resource ID is a short string that allows user to query resource file and distinguish one file from another. It is a filename with or without its extension and its full or partial path.

For example, you have `images/noise/grid_noise.png` asset. You can adress it as `grid_noise`, `grid_noise.png`, `noise/grid_noise.png`, or `images/noise/grid_noise.png`. If several files match this ID, the last file in alphabetic order will be used.

The library accepts IDs in a variety of places. Some examples:
```D
menu.addAction("Settings", "settings", KeyCode.comma, KeyFlag.control);
...
auto image = new ImageWidget("search");
```

CSS accepts resource IDs in url:
```CSS
Bar {
    background-image: url(grid_noise);
}
```

When the same file exists both in embedded and external resources, the app will pick one from external resource directory - it is useful for developing and testing.

### Loading resources

Internal and external files may be loaded in the following way:
```D
string filename = resourceList.getPathByID("file");
immutable(ubyte[]) data = loadResourceBytes(filename);
```
