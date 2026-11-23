# LivLiv设置

## 概述

LivLiv（v2.82.0及以后）是将[LivLiv Player](https://github.com/livliv-dev/player)的 `.livliv` 文件作为角色显示的方式。它是继VRM、Live2D、PNGTuber之后的第四种可选角色模型。

**环境变量**:

```bash
# LivLiv模型（.livliv）的路径。为空表示未选择
NEXT_PUBLIC_SELECTED_LIVLIV_PATH=""

# LivLiv位置和大小设置（位置为相对于画面宽度/高度的比例）
NEXT_PUBLIC_LIVLIV_SCALE="1.0"
NEXT_PUBLIC_LIVLIV_OFFSET_X="0"
NEXT_PUBLIC_LIVLIV_OFFSET_Y="0"
```

::: warning 关于许可
LivLiv的角色未随AITuberKit附带，也不在AITuberKit许可的范围内。LivLiv制作的精选角色可用于个人直播和视频（包括来自平台的收入）。企业或团体的商业使用，以及其他作者的角色，请遵循各自的条款。

AITuberKit不显示LivLiv的画面内标志，而是以README中的说明作为署名。此标志的处理方式仅适用于AITuberKit，并不改变LivLiv Player的许可。用户自己添加的文字以及第三方的标注仍会显示。
:::

## 运行要求

显示LivLiv需要支持WebGL 2的浏览器。不支持时，会显示提示信息来代替角色。

## 模型选择

在角色设置中将模型类型选择为“LivLiv”后，可以从下拉菜单中选择模型。未选择模型时，画面上会显示“请选择模型，或拖放 .livliv 文件。”

准备模型的方法有三种。

### 从LivLiv的角色中选择

下拉菜单的“LivLiv 的角色”中会显示LivLiv公开的精选角色。列表和模型从LivLiv Player的公开页面加载，因此需要网络连接。无法加载时不会显示该项目。

角色的详细信息可通过设置界面上的“LivLiv 的角色”链接（[LivLiv Player的介绍页面](https://github.com/livliv-dev/player#featured-characters)）查看。

### 打开 .livliv 文件

通过“打开 .livliv”按钮选择文件，或将 `.livliv` 文件拖放到角色显示区域。

- 打开的文件会保存在该浏览器中，之后也可以从下拉菜单中选择
- 打开同名文件会替换已保存的模型
- 可打开的文件最大为200MiB
- 无法在其他浏览器或设备上使用

### 放置到 public/livliv

需要在所有设备上使用的模型请放置到 `public/livliv`。`.livliv` 文件或包含 `model.json` 的文件夹会显示在列表中。

```
public/livliv/
├── my-character.livliv        # .livliv 文件
└── another-character/         # 包含 model.json 的文件夹
    └── model.json
```

通过环境变量指定初始模型时，请将 `NEXT_PUBLIC_SELECTED_LIVLIV_PATH` 设置为 `/livliv/my-character.livliv` 或 `/livliv/another-character/` 这样的路径。

## 位置和大小调整

拖动角色可以移动位置。在PC上可以使用鼠标滚轮放大和缩小。调整后的位置和大小会被保存。

点击设置界面上的“重置位置和大小”即可恢复到初始状态。

也可以通过环境变量指定初始值。

- **缩放** (`NEXT_PUBLIC_LIVLIV_SCALE`): 模型的显示大小（0.1〜3.0，默认: 1.0）
- **X坐标偏移** (`NEXT_PUBLIC_LIVLIV_OFFSET_X`): 水平方向的位置。相对于画面宽度的比例，向右为正值
- **Y坐标偏移** (`NEXT_PUBLIC_LIVLIV_OFFSET_Y`): 垂直方向的位置。相对于画面高度的比例，向上为正值

## 表情和口型同步

- 嘴部会根据语音的音量动作，也会联动GPT-Live-1的语音
- 情感标签会反映到表情上。`happy` 为微笑，`angry` / `sad` / `surprised` 为对应的表情，`neutral` 和 `relaxed` 保持普通表情。模型没有对应表情时也保持普通表情
- 不支持动作标签
- 角色会对鼠标指针的移动做出反应

## 关于模型的注意事项

- 在限制模式下，`public/livliv` 的模型列表为空。详情请参阅[限制模式](/zh/guide/restricted-mode)
- 在[嵌入小部件](/zh/guide/other/embed-widget)中，可以将 `modelType` 指定为 `livliv`，并通过 `selectedLivlivPath` 指定要显示的模型
