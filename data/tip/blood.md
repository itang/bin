# blood

## Usage

Blood 通过 musl 目标来生成静态链接的可执行文件. 使用时需要安装`musl-dev` 软件包

```
blood build --target x86_64-unknown-linux-musl -o a-musl
blood build --target x86_64-unknown-linux-musl --release -o a-musl-rel

```

生成的是静态库`.a` ，用于交给 C 或 FFI 嵌入

```
blood build --emit staticlib
```
