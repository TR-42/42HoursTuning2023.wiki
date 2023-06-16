```sh
#!/bin/bash

cd `dirname $0`

git fetch --prune origin "$1:$2"
git checkout --force "$2"

git log -n 1

echo '--- checkout DONE -------------------'

bash run.sh
```