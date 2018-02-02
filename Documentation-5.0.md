Parsing
=======
`Sepia\PoParser\Parser` is the service you need to use to parse PO data.  
It requires a `SourceHandler` implementation in order to read data from a source. This library includes two `SourceHandler` implementations:

- `Sepia\PoParser\SourceHandler\FileSystem`: To read from the file system.
- `Sepia\PoParser\SourceHandler\StringSource`: To read from a string.

Feel free to implement your own `SourceHandler` if those two doesn't fit you.

```
use Sepia\PoParser\SourceHandler\FileSystem;
use Sepia\PoParser\Parser;

$fileHandler = new FileSystem('./translations/en.po');
$parser = new Parser($fileHandler);
```

Once you've instantiated a `Parser` object, you can just call `parse()` method to parse your PO data:
```
$catalog = $parser->parse();
```

`parse()` method returns a `Catalog`, which contains the list of entries found in your PO data source.
Previous examples can be replaced by just a call to the helper method `parseFile()`:

`$catalog = Sepia\PoParser\Parser::parseFile('./translations.po');`


Alternatively, `Sepia\PoParser\Parser` offers two helper methods that you can call statically to obtain a parsed `Catalog`:

- `parseString($string)`: Parses PO data stored in a string.
- `parseFile($filePath)`: Parses PO data stored in a file located in the file system.