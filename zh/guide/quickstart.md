# 快速开始

## 准备工作

使用AITuberKit需要以下软件：

- Node.js: 24.x
- npm: ^11.6.2

## 安装步骤

### 1. 克隆仓库

```bash
git clone https://github.com/tegnike/aituber-kit.git
cd aituber-kit
```

### 2. 安装依赖包

```bash
npm install
```

### 3. 设置环境变量（可选）

如有需要，将`.env.example`文件复制为`.env`并设置环境变量。

```bash
cp .env.example .env
```

::: info
环境变量中设置的值优先级低于在设置界面输入的值。
:::

## 启动开发服务器

```bash
npm run dev
```

在浏览器中打开[http://localhost:3000](http://localhost:3000)即可开始使用AITuberKit。

### 使用启动脚本启动

如果您不熟悉命令行，可以使用双击即可启动的启动脚本：

- **Windows**: 双击 `LAUNCH.bat`
- **macOS**: 双击 `LAUNCH.command`

启动脚本会自动执行依赖安装和开发服务器的启动。

### 使用Docker启动

如果您有Docker环境，也可以使用Docker Compose来启动应用程序。

```bash
# 准备环境变量文件
cp .env.example .env

# 使用Docker Compose启动
docker compose up
```

构建和启动完成后，在浏览器中打开[http://localhost:3000](http://localhost:3000)。

::: tip
Docker Compose启用了热重载功能。源代码的更改会实时反映。
:::

## 画面说明

![Screen Description](/images/quickstart_cm3w4.webp)

- 左上に齿轮图标的设置按钮，可以进行AI角色和语音相关的各种设置
- 设置按钮右侧的对话日志按钮，点击后可以显示与角色的对话历史（可拖动调整宽度）
- 画面中央显示角色，可以拖动调整大小和位置
- 画面下部有麦克风图标的输入框，可以进行文本输入或语音输入与角色对话
- 点击发送按钮（右向箭头）或按Enter键发送消息

## 基本使用方法

### 与AI角色互动

1. 在设置界面输入所选LLM的API密钥
2. 可选择编辑角色的设定提示
3. 上传角色的VRM文件、Live2D文件、PNGTuber图片或.livliv文件，以及背景文件
4. 选择语音合成引擎并调整声音设置。使用日语时，可以试用 [Chibi TTS](/zh/guide/voice-settings#chibi-tts)，无需语音合成服务的 API 密钥
5. 通过输入表单开始与角色对话

### AITuber直播

1. 在设置界面打开Youtube模式
2. 输入Youtube API密钥和Youtube Live ID
3. 其他设置与"与AI角色互动"类似
4. 开始Youtube直播，确认角色能够响应评论
5. 打开对话持续模式，使AI在没有评论时也能主动发言

## 下一步

- 使用[简易设置](/zh/guide/easy-setup)集中配置最初需要的设置
- 在[基本设置](/zh/guide/basic-settings)中进行详细设置
- 在[角色设置](/zh/guide/character/common)中自定义AI角色
- 在[AI设置](/zh/guide/ai/common)中调整AI行为
- 在[语音设置](/zh/guide/voice-settings)中配置语音合成
- 在[音声入力设置](/zh/guide/speech-input-settings)中配置音声输入
- 在[Youtube设置](/zh/guide/youtube-settings)中设置AITuber直播
- 在[幻灯片设置](/zh/guide/slide-settings)中配置幻灯片模式
- 在[图片设置](/zh/guide/image-settings)中配置图片上传和放置
