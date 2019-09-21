```
mkdir -p /tmp/a
cd a
mailq | grep "^[A-F0-9]" | awk '{ gsub("*","",$1); print $1 }' | xargs -I{} sh -c 'postcat -q $1 > $1' sh {}
tar zcvf a.tar.gz ./a
```