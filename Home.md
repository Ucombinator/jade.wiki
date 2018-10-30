# Overview

# Maven
Browse Maven: https://central.maven.org/maven2/

## Maven Files

Root in google: https://storage.googleapis.com/maven-central/repos/central/data

Root on webserver: https://central.maven.org/maven2/

File Extensions:
-  .asc: PGP signatures
-  .md5: MD5 hash
-  .sha1: SHA-1 hash

Directories
- .index
- .m2e: Maven to Eclipse: https://www.eclipse.org/m2e/
- .meta

### Hash files
Every <foo>.md5 or <foo>.sha1 has a corresponding <foo> with a small number of exceptions.

- central-metadata.json (curriously these are hidden in the direcotry listing (though they are accessible))
- maven-metadata.xml (these are all inside .<bar> folders (either .DAV or .svn) (were they hidden from the cleanup process?))
  (one is '#maven-metadata.xml')
- <foo>.gz (most are in a .index folder but 4 are just in random places)
...

## Signature files
TODO: .asc files
