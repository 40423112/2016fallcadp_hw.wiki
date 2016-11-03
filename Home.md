Welcome to the 40423112's 2016fallcadp_hw wiki

###個人BLOG
<p>[個人作業網誌](https://40423112.github.io/2016fallcadp_hw/)<p>


###9/22筆記 
<p>1.創2016fallcadp_hw <p>
<p>將README打勾 <p>
<p>格式:python 加密:agpl <p>
<p>新增gh-pages分支 <p>
<p>進入setting 點branches <p>
<p>將master變更為gh-pages <p>      
<p>update <p>
<p>2.git clone 2016fallcadp_hw <p>
<p>cd 2016fallcadp_hw <p>
<p>git branch <p>
<p>git checkout gh-pages<p>
<p>git branch<p>
<p>3.學號.github.io <p>
<p>將README打勾 <p>
<p>格式:python 加密:agpl <p>
<p>點選create new file <p>
<p>打入index.html 點commit new file <p>
<p>4.創 2016fallcadp_ag6 <p>
<p>將README打勾 <p>
<p>格式:python 加密:agpl <p>
<p>將2016fallcadp_ag100 clone<p>
<p>cd 2016fallcadp_ag100 git branch git checkout gh-pages git branch<p>
<p>git submodule add -b gh-pages https://github.com/學號/2016fallcp_ag6 學號<p>
<p>git staus(檢查) 依序將隊友的資料夾加入<p>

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