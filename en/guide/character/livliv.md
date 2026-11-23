# LivLiv Settings

## Overview

LivLiv (v2.82.0 and later) displays a `.livliv` file for [LivLiv Player](https://github.com/livliv-dev/player) as the character. You can select it as the fourth character model type, alongside VRM, Live2D, and PNGTuber.

**Environment Variables**:

```bash
# Path to a LivLiv model (.livliv). Empty until one is chosen
NEXT_PUBLIC_SELECTED_LIVLIV_PATH=""

# LivLiv position and size settings (position is a share of the screen width / height)
NEXT_PUBLIC_LIVLIV_SCALE="1.0"
NEXT_PUBLIC_LIVLIV_OFFSET_X="0"
NEXT_PUBLIC_LIVLIV_OFFSET_Y="0"
```

::: warning About the license
LivLiv characters are not bundled with AITuberKit and are not covered by the AITuberKit license. The featured characters made by LivLiv can be used for personal streams and videos, including ones that earn platform revenue. Commercial use by companies and organizations, and characters by other authors, follow their own terms.

AITuberKit does not show the LivLiv on-screen logo and treats the notice in the README as the credit. This handling of the logo applies to AITuberKit and does not change the LivLiv Player license. Text added by the user and notices from third parties are still displayed.
:::

## Requirements

Displaying LivLiv requires a browser that supports WebGL 2. If it is not supported, a message is shown instead of the character.

## Model Selection

When you choose "LivLiv" as the model type in the character settings, you can select a model from the dropdown. While no model is selected, the screen shows "Choose a model or drop a .livliv file."

There are three ways to prepare a model.

### Choose from the LivLiv characters

The "LivLiv characters" group in the dropdown lists the featured characters published by LivLiv. The list and the models are loaded from the LivLiv Player public page, so an internet connection is required. If they cannot be loaded, this group is not shown.

You can check the details of the characters from the "LivLiv characters" link on the settings screen (the [LivLiv Player featured characters page](https://github.com/livliv-dev/player#featured-characters)).

### Open a .livliv file

Choose a file with the "Open .livliv" button, or drag and drop a `.livliv` file onto the character display area.

- The opened file is saved in that browser and can be selected from the dropdown afterwards
- Opening a file with the same name replaces the saved model
- Files of up to 200 MiB can be opened
- The model is not available from other browsers or devices

### Place it in public/livliv

Place models that should be available on every device in `public/livliv`. `.livliv` files and folders that contain `model.json` appear in the list.

```
public/livliv/
├── my-character.livliv        # .livliv file
└── another-character/         # Folder containing model.json
    └── model.json
```

To specify the initial model with an environment variable, set `NEXT_PUBLIC_SELECTED_LIVLIV_PATH` to a path such as `/livliv/my-character.livliv` or `/livliv/another-character/`.

## Position and Size Adjustment

Drag the character to move it. On a PC, use the mouse wheel to zoom in and out. The adjusted position and size are saved.

Press "Reset Position and Size" on the settings screen to return to the initial state.

You can also specify the initial values with environment variables.

- **Scale** (`NEXT_PUBLIC_LIVLIV_SCALE`): Display size of the model (0.1 to 3.0, default: 1.0)
- **X Offset** (`NEXT_PUBLIC_LIVLIV_OFFSET_X`): Horizontal position, as a share of the screen width. Positive values move right
- **Y Offset** (`NEXT_PUBLIC_LIVLIV_OFFSET_Y`): Vertical position, as a share of the screen height. Positive values move up

## Expressions and Lip Sync

- The mouth moves according to the audio volume. It also follows GPT-Live-1 audio
- Emotion tags are reflected in the expression. `happy` becomes a smile, `angry` / `sad` / `surprised` become the matching expressions, and `neutral` and `relaxed` keep the normal expression. If the model does not have the matching expression, the normal expression is used
- Motion tags are not supported
- The character reacts to the movement of the mouse pointer

## Notes on Models

- In restricted mode, the model list for `public/livliv` is empty. See [Restricted Mode](/en/guide/restricted-mode) for details
- In the [embed widget](/en/guide/other/embed-widget), you can specify `livliv` for `modelType` and the model to display with `selectedLivlivPath`
