EPUBs for testing the app are located in the `books` directory.

## IDPF EPUB3 Samples
Some of the test EPUBs [use the IDPF epub3-samples examples](https://github.com/IDPF/epub3-samples); these are expected to be checked out in a parallel directory  to `cozy-sun-bear`:

```
$ cd .. # if you are in the cozy-sun-bear directory
$ git clone https://github.com/IDPF/epub3-samples.git
$ cd cozy-sun-bear
```

## Local EPUB3 Samples
You can also maintain a locally curated directory of EPUB3 files. Put unpacked EPUBs in a directory called `epub3-local` that is parallel to `cozy-sun-bear` project directory. Like the IDPF EPUB3 samples, the dev server also looks into `books/epub3-local`, which should be a symlink to that locally curated directory.

### HathiTrust Sample

https://drive.google.com/drive/folders/0B0RO2MDUVSekMmhKTnNGUTBsX1k?usp=sharing

### U-M Press Samples

https://drive.google.com/drive/folders/0B_JnCrIk48N0YUJBOUFkejBjMWc?usp=sharing