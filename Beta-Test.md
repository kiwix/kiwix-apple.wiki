## Current Build
### 1.5.2 Alpha
Description: this build add support for indexed search

Rule for identifying xapian indexes:
if you have xyz.zim or xyz.zimaa, xyz.zimab, etc, please name your index folder xyz.zim.idx.

What to test:  
* indexed search
* universal search when have books with and without index at the same time.

Note:
* Now the universal (multi book) search put xapian research results in front of old search suggestion smart result. In the future, there will be other sorting choices.
