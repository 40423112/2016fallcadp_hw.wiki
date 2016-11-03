Welcome to the 2016fallcadp_hw wiki


[個人作業網誌](https://40423112.github.io/2016fallcadp_hw/)

###設定PROXY 
###git config --global https.proxy http://proxy.mde.tw:3128
###git config --global http.proxy http://proxy.mde.tw:3128

###如何把組員HW拉回組的倉儲
###git clone 2016fallcpa cd 2016fallcpa;
###git submodule add -b gh-pages https://github.com/學號/2016fallcp_ag6 學號 (表示要追蹤子模組的 gh-pages branch;
###git submodule init,利用 git submodule update;
###git pull origin gh-pages --recurse-submodules;
###使用 git submodule foreach "(git checkout gh-pages; git pull)&";
###git submodule update --init --recursive;