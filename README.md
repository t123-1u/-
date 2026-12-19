# taotao

用于切割的器械。

## 简介

ActionScript 3 的 FlashDevelop 练手项目，用来搭一个规范的 Flash 项目结构。功能代码还在填充中，目前 `Main.as` 编译后会在左上角显示 `taotao`。

## 开发环境

- FlashDevelop
- Flex SDK 或 Adobe AIR SDK（FlashDevelop 首次编译时会提示配置）

## 编译运行

1. 用 FlashDevelop 打开仓库根目录下的 `taotao.as3proj`
2. 按 F8 编译，产物在 `bin/taotao.swf`
3. 运行时屏幕左上角显示 `taotao`，说明骨架通了

## 目录结构

- `src/Main.as` — 文档类，程序入口
- `src/com/taotao/` — 自己的包命名空间，后续类放这里
- `assets/images/`、`assets/sounds/`、`assets/data/` — 图片、声音、配置数据
- `assets/` 下各目录的 `.gitkeep` 是占位文件，放入真实资源后可删

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
