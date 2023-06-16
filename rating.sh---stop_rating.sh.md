ref: https://qiita.com/shinido/items/f25f71fc782ea56f0a45
```sh:rating.sh
#!/bin/bash

cd `dirname $0`/42HoursTuning2023

git fetch --prune origin "+$1:$2"
git checkout --force "$2"

git log -n 1

echo '--- checkout DONE -------------------'

bash run.sh
```

---

```sh:stop_rating.sh
#!/bin/bash

PID=`ps ax | grep '/home/azureuser/rating.sh$' | awk '{print $1}'`

if [ "$PID" != '' ]; then
  kill "$PID"
fi
```