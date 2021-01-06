# 常用命令

## 下载并显示进度
rsync -av --progress t01/demo.zip t02/

如果只想同步源目录source里面的内容到目标目录destination，则需要在源目录后面加上斜杠。

## 将本地内容同步到远程

rsync -av source/ username@remote_host:destination

# links

http://www.ruanyifeng.com/blog/2020/08/rsync.html