# gm_json

`gm_json` 模块是对开源 [`nlohmann/json`](https://github.com/nlohmann/json) 库的封装，提供更简单、易用的 JSON 操作接口。
保留`nlohmann/json` 库原始开源协议。
编写该模块代码时，`nlohmann/json` 库版本为 `3.12.0`。

## 目录结构

```bash
gm_json/
├── build/               # 编译输出目录
├── CMakeLists.txt
├── examples/            # 示例代码
│   ├── CMakeLists.txt
│   └── example_json.cpp
├── gm_json/             # 模块核心源码
│   ├── CMakeLists.txt
│   └── gm_json.hpp
├── LICENSE
├── README.md
└── third_party/
    └── nlohmann/        # nlohmann/json 库源码
        └── json.hpp
```

## 编译与运行

### 编译

```bash
$ mkdir build
$ cd build
$ cmake ..
$ make
```

编译完成后，`build` 目录结构如下（仅说明关键文件）：

``` bash
build/
└── examples/
    └── example_json # 可执行文件
```

### 运行示例

```bash
$ cd build/examples
$ ./example_json
```

## 移植

将 `gm_json` 目录下的源码文件复制到你的项目目录中，并在代码中包含 `gm_json.hpp` 头文件。
可参考 `gm_json/CMakeLists.txt` 中的写法，将其作为一个独立模块进行编译。

## 注意事项

- 还需要在项目源码中包含 `nlohmann/json` 库源码
- 接口行为及返回值请以头文件注释为准

## 问题与建议

有任何问题或建议欢迎提交 [issue](https://github.com/general-modules/gm_json/issues) 进行讨论。
