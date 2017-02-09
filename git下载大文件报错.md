```
fatal: The remote end hung up unexpectedly
fatal: early EOF
fatal: index-pack failed
可以这样解决：
git config --global core.compression 0
git clone --depth 1 https://chromium.googlesource.com/chromium/src
```