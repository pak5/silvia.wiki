[Silvia] this is backup console program that copy files from targets to destinations in zip format.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

Please understand the above. I've create program with good intentions but it may fail. You may lost your data if use it.
Please take care about your data. The program is more for educational purposes or use on your own rist.

To understand how it works let's see example of usage :

1.Create file with source pathes e.g : 

  C:\\silvia_source_default.txt
  
  inside you enter in spearate lines pathes to files or folders you want to backup e.g :
     
  F:\file.txt
  F:\directory_with_images
     
  That's list of source files that program will zip and copy.
  
2.Now let's say you connected two pendrives to your PC, those are F:\\ and G:\\
3.You put files silvia_target_default.txt in F:\\ and G:\\ - program will look for target files to copy files to this locations.
4.Now if you run program it will copy your F:\file.txt and F:\\directory_with_images as zipped archived files into F:\\ and G:\\ pendrives.
  In this manner you done backup your list of files defined in C:\\silvia_source_default.txt to your two pendrives.    
 
In simple words program recognize source files on top of you discs and target files and do copy files listed in 
source files into volumes where target files are stored. 

The idea is to allow user to easily configure his target and destination to backup. With silvia backup you can quickly define 
source files with list of files/dirs to backup and very quickly define targets by simply creating empty txt files on your
target devices. Program will work with volumes found on computer where he is run. You have to explicitly define 
remote locations (network drives) via config files.

Thanks,
Paweł
         