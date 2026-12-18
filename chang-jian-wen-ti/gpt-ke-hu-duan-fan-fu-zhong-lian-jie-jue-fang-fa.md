# GPT 客户端反复重连解决方法



如果 Codex 出现网络连接失败、请求超时等问题，可以尝试开启系统代理支持。

### 一、Windows 配置方法

**第一步：打开配置目录**

1. 按下键盘 `Win + R`。
2. 输入：

```
%USERPROFILE%\.codex
```

3. 按回车，打开配置目录。

**第二步：打开配置文件**

找到 `config.toml` 文件，使用记事本打开。

如果没有该文件，可以新建一个，注意文件后缀必须是 `.toml`。

**第三步：添加配置**

在文件中找到 `[features]` 区块，添加：

```toml
[features]
respect_system_proxy = true
```

如果已经存在 `[features]`，不要重复添加，只需要在下面增加：

```toml
respect_system_proxy = true
```

**第四步：保存并重启**

保存文件，完全退出 GPT，再重新打开。

***

### 二、macOS 配置方法

**第一步：打开终端**

按下 `Command + Space`，搜索 Terminal（终端）并打开。

**第二步：打开配置文件**

复制以下命令并执行：

```bash
mkdir -p ~/.codex
open -e ~/.codex/config.toml
```

**第三步：添加配置**

在文件中添加：

```toml
[features]
respect_system_proxy = true
```

如果已经存在 `[features]`，不要重复添加。

**第四步：保存并重启**

按 `Command + S` 保存，完全退出 Codex 后重新打开。

***

### 三、注意事项

1. <mark style="color:red;">请确保Flclash模式为 虚拟网卡 +规则</mark>
2. 修改后必须完全退出并重新启动 GPT。
3. 如果配置文件已经有 `[features]`，不要重复创建。
4. 此功能是让 GPT 遵循系统代理设置，不代表所有网络请求都强制经过代理。
