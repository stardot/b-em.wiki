It is best to make sure your  system is up to date first then open a terminal.<br>
from your home directory.<br>
Let get some packages:<br>
```sudo apt-get install build-essential git liballegro5-dev```<br>
Now let's get the code:<br>
```git clone https://github.com/stardot/b-em.git```<br>
Switch to the project directory:<br>
```cd b-em```<br>
Build the executable:<br>
```./autogen.sh && ./configure && make```<br>
If you have a multi-core processor you can cut the build time by using -j, for example:<br>
```make -j4```<br>
as the final part of the above.  Hopefully, time to run it:<br>
```./b-em```




