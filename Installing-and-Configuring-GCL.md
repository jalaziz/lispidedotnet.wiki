## Downloading GCL
#### Step 1
You can download GCL from ftp://ftp.gnu.org/pub/gnu/gcl/. I recommend using the ANSI installer found [here](ftp://ftp.gnu.org/pub/gnu/gcl/gcl_2.6.7.mingw32_ansi_japi_20080106.exe).

#### Step 2
Once you have downloaded GCL, install it into a directory of your choosing. Next we must configure GCL to work with LispIDE.Net.

## Configuring GCL
#### Step 1
If you installed GCL in the default install directory, skip to Step 2. If you chose your own install directory for GCL, you have to modify the path of the GCL in `gcl1.bat`. To do this, locate `gcl1.bat` in the bin directory of the GCL install location.
For example, on my computer, I installed GCL in `C:\GCL-ANSI`.

You must then open the bin directory and open both `gcl.bat` and `gcl1.bat` in notepad. Copy the appropriate paths from `gcl.bat` to `gcl1.bat`.

**gcl.bat**
![gcl.bat](imgs/gcl.png)

**gcl1.bat (after being modified)**
![gcl1.bat](imgs/gcl1.png)

After modifying `gcl1.bat`, save your changes and proceed to Step 2.

#### Step 2
Start LispIDE.Net and select `Settings->Set Lisp Path`.
![Select Lisp Path](imgs/selectpath.png)

#### Step 3
Browse to the `bin` directory in the GCL install folder and select `gcl1.bat`.
![Select GCL Folder](imgs/selectgcl1.png)

#### Step 4
Click `Open`. The GCL REPL should now start in the `Lisp Pipe` window.
![Open](imgs/open.png)

![Lisp Pipe](imgs/lisppipe.png)