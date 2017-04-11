It's good to store directory information of the image, especially for public images.

Two problems to solve:

### 1. Representation of directory tree

For any entry: {property1, property2, property3, property4, ...}

for example: {"main.c", ...}

for an directory, append a list of entries to its property list:

{property1, property2, ..., [{...}, {...}, {...}, ...]}

### 2. Representation of directory tree diff, as a series of change log
> 
	cd /home/lihuiba
	+{"asdf.go", ...}
	-{"temp", ...}
	-{"a.out", ...}
	+{"a.out", ...}
	={"main.c", ...}
	+{"2017-04", ..., [{"a.txt", ...}, {"b.pdf", ...}]}
	cd ../zhangzhiming
	...
	cd /etc
	...
> 
In which, a leading "cd" changes "current" directory; a leading "+" adds one or more entries; a leading "-" removes one or more entries; a leading "=" updates an entry.



