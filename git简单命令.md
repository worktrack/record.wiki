#【设置用户名和email】
git config --global user.email "YOUR EMAIL ADDRESS"
git config --global user.name "YOUR NAME"

#【构建本地版本库并提交】
# 初始化
git init
# 将改动的地方添加到版本管理器
git add .
# 提交到本地的版本库，引号里面是你对本次提交的说明信息
git commit -m "changes log"
git remote add origin https://github.com/worktrack/golang.git
# 将本地的版本库提交到远程
git push -u origin master

#【从远程克隆版本库】
git clone https://github.com/worktrack/record.git
git add .
git commit -m "changes log"
git push -u origin master
# 将远程的更新取回本地库
git fetch origin master