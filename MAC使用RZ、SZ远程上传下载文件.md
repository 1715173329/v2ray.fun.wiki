# 安装
`brew install lrzsz
wget -P /usr/local/bin/ -c "https://raw.github.com/mmastrac/iterm2-zmodem/master/iterm2-send-zmodem.sh"
wget -P /usr/local/bin/ -c "https://raw.github.com/mmastrac/iterm2-zmodem/master/iterm2-recv-zmodem.sh"
chmod a+x /usr/local/bin/iterm2-*`
# 设置
设置iterm2，`command+,`打开设置，点击`profile`点击`Advance`标签，在`Triggers`下面点击`Edit`，在弹出的窗口中点击➕
分别填入下面的参数：
`Regular expression: \*\*B0100
Action: Run Silent Coprocess
Parameters: /usr/local/bin/iterm2-send-zmodem.sh
Instant: checked

Regular expression: \*\*B00000000000000
Action: Run Silent Coprocess
Parameters: /usr/local/bin/iterm2-recv-zmodem.sh
Instant: checked`
![](https://user-images.githubusercontent.com/4246425/33239310-19aacdb4-d2da-11e7-9e04-e34633a87150.png)
记住不要用tmux，否则会传输失败，目前暂时无法解决。
# 参考链接
[mmastrac/iterm2-zmodem](https://github.com/mmastrac/iterm2-zmodem)