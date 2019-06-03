03/06/2019 <br>

**PROJECT OUTLINE** <br>
* in dash <br>
uxui -> server side -> ss.sh -> output -> uxui <br>
* in shell (AWS) <br>
deploy what is in dash <br>
* in docker <br>
everything is packaged into this so that it can be downloaded and run off of AWS <br>

MVP <br>
input: gene or uniprot list <br>
black box: ss <br>
output: 4 csv files with information about fold, family, super family, domain <br>

Extra <br>
info graphics: pie chart of genes, manhattan plot (y = -log(p), x = gene) linked to 3D info of structures <br>
autoencoder that is used for tissue, drug, adverse effect recapitulation <br>

**GOALS**
1. shell (bash)
2. github
3. dash app
4. deploy server
5. docker

**NOTES** <br>

**1. shell (bash) commands** <br>
**general:** <br>
cd : takes you to a directory <br>
. : current directory <br>
.. : directory a step back <br>
ls : lists files in directory <br>
ls -l : gives info about those files including permissions for reading, writing, editing <br>
cat filename.txt : prints out everything in the file (do not use if small file) <br>
less filename.txt : allows you to scroll through large file <br>
chmod "a+x" filename.txt : changes editing permission of file so all can edit <br>
./filename.txt : runs file <br>
mv filename.txt ../test.sh : moves filename.txt to the directory a step back, changes the file type to .sh and name to test <br>
cp test.sh NewDirectory : copies test.sh into NewDirectory <br>
scp test.sh username@tango.anbg.mssm.edu : copies test.sh into tango <br>

**emacs:** <br>
emacs: text editing <br>
emacs file_name.txt : makes new text file and opens with emacs <br>
ctrl x s : in emacs saves file <br>
ctrl x c: in emacs exits file <br>

**2. github** <br>
git pull origin master <br>
emacs filename.md <br>
git add filename.md <br>
git commit -m "write label here" <br>
git push origin master <br>

**3. dash app** <br>