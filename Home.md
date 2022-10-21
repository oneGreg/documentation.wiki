Welcome to the documentation wiki!

Example of a link [schemaspy](schemaspy)

## download github repository as zip file

```
GH_USER=REPLACE_WITH_USER
GH_REPO=REPLACE_WITH_REPO
GH_BRANCH=REPLACE_WITH_BRANCH \
wget https://github.com/${GH_USER}/${GH_REPO}/archive/refs/tags/${GH_BRANCH}.zip \
-O "${GH_REPO}-${GH_BRANCH}.zip" && \ 
unzip ./"${GH_REPO}-${GH_BRANCH}.zip" && \
rm ./"${GH_REPO}-${GH_BRANCH}.zip"

```
## unzip specific dir from zip 
`unzip src.zip 'path/in/archive/**/*' -d /target/dir/`

## just for fun
Windows 10 includes curl.exe:
`curl.exe --output index.html --url https://superuser.com`