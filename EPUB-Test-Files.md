EPUBs for testing the app are located in the `books` directory.

## IDPF EPUB3 Samples
Some of the test EPUBs use the IDPF epub3-samples examples; these are expected to be checked out in same directory containing cozy-sun-bear:

```
$ cd .. # if you are in the cozy-sun-bear directory
$ git clone https://github.com/IDPF/epub3-samples.git
$ cd cozy-sun-bear
```
## Local EPUB3 Samples
The dev server (`./tools/serve`) now also looks into `books/epub3-local`, which should be a symlink to locally curated directory located in the same directory as your epub3-samples clone. You can put unpacked epubs there to use in the "read an epub" example.