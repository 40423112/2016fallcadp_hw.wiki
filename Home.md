Welcome to the 40423112's 2016fallcadp_hw wiki

###個人BLOG
<p>[個人作業網誌](https://40423112.github.io/2016fallcadp_hw/)<p>

###設定PROXY 
<p>git config --global https.proxy http://proxy.mde.tw:3128<p>
<p>git config --global http.proxy http://proxy.mde.tw:3128<p>

###如何把組員Hw拉回組的倉儲
<p>git clone 2016fallcpa cd 2016fallcpa<p>
<p>git submodule add -b gh-pages https://github.com/學號/2016fallcp_ag6 學號<p> 
<p>(表示要追蹤子模組的 gh-pages branch)<p>
<p>git submodule init,利用 git submodule update<p>
<p>git pull origin gh-pages --recurse-submodules<p>
<p>git submodule foreach "(git checkout gh-pages; git pull)&"<p>
<p>git submodule update --init --recursive<p>