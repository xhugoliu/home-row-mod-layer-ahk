<a id="zh"></a>

# home-row-mod-layer-ahk

<p align="center"><a href="#en">English</a></p>

一个 AutoHotkey v1 脚本，用来把笔记本自带键盘改造成类似个人分体键盘工作流的精简版本。

脚本聚焦于我从个人 ZMK keymap 中最常用的部分：

- 主键区 `s d f g h j k l` 上的 home-row 修饰键
- 长按 `Space` 进入导航层
- `e + r` 并击输出 `Tab`
- `f + j` 并击输出 `F20`

原始键盘布局与行为定义见：

- https://github.com/xhugoliu/zmk-config-pskeeb5

## 运行要求

- Windows
- AutoHotkey v1.1

## 使用方法

运行 `home_row_mod_layer.ahk`。

默认时间阈值：

- 点按/长按阈值（tap-hold）：`180 ms`
- 并击阈值（chord）：`50 ms`

## 说明

这是面向笔记本键盘的精简适配，并非完整 ZMK keymap 的 1:1 移植。

## 许可证

[MIT](./LICENSE)

---

<a id="en"></a>

# home-row-mod-layer-ahk

<p align="center"><a href="#zh">简体中文</a></p>

An AutoHotkey v1 script for using a laptop keyboard like a reduced version of my split keyboard workflow.

The script focuses on the parts I use most from my ZMK keymap:

- home-row mods on `s d f g h j k l`
- `Space` as a navigation layer when held
- `e + r` chord for `Tab`
- `f + j` chord for `F20`

The original keyboard layout and behavior live here:

- https://github.com/xhugoliu/zmk-config-pskeeb5

## Requirements

- Windows
- AutoHotkey v1.1

## Usage

Run `home_row_mod_layer.ahk`.

Default timing values:

- tap-hold threshold: `180 ms`
- chord threshold: `50 ms`

## Notes

This is a laptop-keyboard adaptation, not a full 1:1 port of the complete ZMK keymap.

## License

[MIT](./LICENSE)
