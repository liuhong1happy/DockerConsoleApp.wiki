## 创建文件存储GIT用户名和密码

inux下：在~/下， touch创建文件 .git-credentials, 用vim编辑此文件，输入内容格式：

    touch .git-credentials

    vim .git-credentials

    https://{username}:{password}@github.com

（说明：此处应为https://username:password@github.com）

## 添加Git Config 内容

进入git bash终端， 输入如下命令：

    git config --global credential.helper store

执行完后查看%HOME%目录下的.gitconfig文件，会多了一项：

    [credential]

        helper = store

重新开启git bash会发现git push时不用再输入用户名和密码