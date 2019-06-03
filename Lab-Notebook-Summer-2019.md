03/06/2019
**project outline**
_in dash_
uxui -> server side -> ss.sh -> output -> uxui
_in shell (aws)_
deploy what is in dash
_in docker_
everything is packaged into this so that it can be downloaded and run off of AWS
_mvp_
workflow:
input: gene or uniprot list
black box: ss
output: 4 csv files with information about fold, family, super family, domain
_extra_
info graphics: pie chart of genes, manhattan plot (y = -log(p), x = gene) linked to 3D info of structures, autoencoder that is used for tissue, drug, adverse effect recapitulation
**goals**
1. shell (bash)
2. github
3. dash app
4. deploy server
5. docker

_1.shell (bash)_
**shell commands:**
**general:**
cd : takes you to a directory
. : current directory
.. : directory a step back
ls : lists files in directory
ls -l : gives info about those files including permissions for reading, writing, editing
cat filename.txt : prints out everything in the file (do not use if small file)
less filename.txt : allows you to scroll through large file
chmod "a+x" filename.txt : changes editing permission of file so all can edit
./filename.txt : runs file
mv filename.txt ../test.sh : moves filename.txt to the directory a step back, changes the file type to .sh and name to test
cp test.sh NewDirectory : copies test.sh into NewDirectory
scp test.sh username@tango.anbg.mssm.edu : copies test.sh into tango
**emacs:**
emacs: text editing
emacs file_name.txt : makes new text file and opens with emacs
ctrl x s : in emacs saves file
ctrl x c: in emacs exits file

_2. github_
git pull origin master
emacs filename.md
git add filename.md
git commit -m "write label here"
git push origin master

_3. dash app _