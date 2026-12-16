# 在命令行查找文件

假设你想找到处理 HTTP 请求的 Go 文件 . 你记得的是文件名中的 `server` , 还是代码里的 `serveHTTP` ?

1. 记得文件名的一部分 , 用 `find` 或 `fd` .
2. 只记得文件里的某段文字 , 用 `rg` .
3. 名字记不全 , 想边输入边挑选 , 用 `fd` 配合 `fzf` .

macOS 自带 `find` . 其余三个工具也能在其他系统上使用 . 在 macOS 上可以用 Homebrew 安装 :

```bash
brew install fd ripgrep fzf
```

下面假设终端的工作目录是 `/Users/zelong/Desktop/acm-oj-new/acm-platform` . `pwd` 可以显示工作目录 . 命令中的 `.` 就是这个目录 , `cmd` 则是它下面的 `/Users/zelong/Desktop/acm-oj-new/acm-platform/cmd` .

## 1. find : 从哪里开始找 , 找什么名字

```bash
find . -type f -name '*server*'
```

`find` 从 `.` 开始逐层查找子目录 . `-type f` 只保留普通文件 , `-name` 只匹配文件名 , 不匹配前面的目录名 . 结果中会有 :

```text
./cmd/acm/server.go
./cmd/acm/server_test.go
```

`-name` 要匹配完整文件名 . `*` 代表任意一段字符 , 也可以是空串 . 两边都写 `*` 就允许 `server` 出现在任意位置 . 单引号让终端把 `*` 原样交给 `find` .

```bash
# 知道完整文件名 , 只在 cmd 及其子目录中查找
find cmd -type f -name 'main.go'

# 忽略大小写 , 查找名字含 server 的 Go 文件
find . -type f -iname '*server*.go'

# 只查名字是 acm 的目录
find . -type d -name 'acm'

# 只查工作目录直属的文件 , 不进入子目录
find . -maxdepth 1 -type f -name '*.go'
```

最后一条不会找到 `cmd/acm/main.go` . 起点 `.` 算第 0 层 , `cmd` 是第 1 层 , `acm` 是第 2 层 , `main.go` 在第 3 层 .

需要绝对路径时 , 把起点 `.` 换成 `"$PWD"` . 终端会把 `$PWD` 替换为工作目录的绝对路径 .

```bash
find "$PWD" -type f -name 'main.go'
# /Users/zelong/Desktop/acm-oj-new/acm-platform/cmd/acm/main.go
```

## 2. fd : 已知文件名的一部分

```bash
fd -t f server cmd
```

`fd` 先写搜索条件 `server` , 再写起点 `cmd` . 省略起点时 , `fd` 从工作目录开始找 .

`fd` 默认用正则表达式匹配文件名中的一段文字 , 所以查 `server` 不必在两边写 `*` . 想沿用 `find -name` 的通配符写法 , 可以加 `-g` .

```bash
fd -t f -g 'main.go' cmd    # 匹配完整文件名
fd -t f -e go server cmd    # 文件名含 server , 扩展名为 go
fd -t d -g 'acm'            # 只查目录
fd -t f -a server           # 输出绝对路径
```

`fd` 默认在搜索词全为小写时忽略大小写 , 含大写字母时区分大小写 . `-i` 强制忽略大小写 , `-s` 强制区分大小写 .

**为什么 `find` 找得到 , `fd` 却找不到 ?** `fd` 默认跳过隐藏文件和隐藏目录 , 在 Git 仓库中还会遵守 `.gitignore` 等忽略规则 . `find` 默认没有这两项过滤 .

```bash
fd -H -t f -g '.env'       # 包含隐藏文件 , 仍遵守忽略规则
fd -H -I -t f -g '.env'    # 同时取消忽略规则
```

## 3. rg : 只记得代码里的文字

`ripgrep` 的命令名是 `rg` . 假设你记得 `serveHTTP` , 但不知道哪个文件定义了它 :

```bash
rg -n -F 'serveHTTP(' cmd
```

`rg` 逐行搜索文件内容 . `-n` 显示行号 , `-F` 按原文查找 , 这样 `(` 就是普通的左括号 . 省略 `-F` 时 , `rg` 会把搜索词当作正则表达式 .

这条命令既能找到 `server.go` 中的定义 , 也能找到 `main.go` 中的调用 . 如果只想找定义 , 可以把 `func ` 也写进搜索词 .

```bash
rg -n -F 'func serveHTTP(' cmd     # 查找这段函数声明
rg -l -F 'serveHTTP(' cmd          # 只列出内容匹配的文件路径
rg -n -i -g '*.go' 'servehttp' .   # 只搜 Go 文件 , 忽略大小写
rg --files -g '*server*.go' cmd    # 只按文件名筛选 , 不读文件内容
```

`rg` 默认也会跳过隐藏文件和被忽略的文件 . 需要时加 `--hidden` 和 `--no-ignore` . `rg -H` 的作用是显示文件名 , 不是搜索隐藏文件 .

## 4. fd 和 fzf : 只记得几个字母

```bash
fd -t f -e go '' cmd | fzf
```

`''` 是空搜索词 , 表示不限制文件名 . `fd` 因此把后面的 `cmd` 当作搜索起点 , 列出该目录及其子目录中的 Go 文件 . `|` 把这些路径交给 `fzf` , 每行是一条候选路径 .

在 `fzf` 中输入 `svt` , `server_test.go` 就能匹配 : `s`、`v`、`t` 按顺序出现即可 , 不必相邻 . `fzf` 匹配的是整条候选路径 , 目录名也参与匹配 .

用上下键选择 , 按 Enter 输出选中的路径 , 按 Esc 取消 . 这条命令不会切换目录 .

同样的写法也可以用来挑选内容匹配的文件 : `rg -l -F 'serveHTTP(' cmd | fzf` .
