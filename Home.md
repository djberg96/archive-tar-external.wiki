## Description
A simple tar & compress library that nicely wraps external system calls.

## Installation
`gem install archive-tar-external`
   
## Synopsis
```ruby
require 'archive/tar/external' # or 'archive-tar-external'
   
# Create an archive of all files with an ".rb" extension, the long way.
t = Archive::Tar::External.new('test.tar')
t.create_archive('*.rb')
t.compress_archive('gzip')
   
# Same, but the short way.
t = Archive::Tar::External.new('test.tar', '*.rb', 'gzip')
```

## Prerequisites
* A tar command line program, e.g. tar, gtar, etc.
* At least one compression program, e.g. gzip, bzip2, zip, etc.
   
## Known Issues

### Solaris
The tar program that comes with Solaris will not raise an error if you
try to expand a file from an archive that does not contain that file.

### OSX
The BSD tar that ships on Mac does not implement the -u option properly by default
because it doesn't handle nanosecond timestamps. Consequently it will add a file to
the archive even if the timestamp of the file hasn't actually changed.

The OSX issue was effectively addressed in version 1.5.0, where the default
archive format was added and set to 'pax'.

If you come across any other issues, please report them on the project
page at https://github.com/djberg96/archive-tar-external.

## History
This project was originally named "archive-tarsimple", but was renamed
on April 7, 2006. Versions of this gem prior to that date are no longer
available.

## License
Apache-2.0
