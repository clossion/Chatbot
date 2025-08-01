# LLM试验田 - 大语言模型测试平台

LLM试验田是一个基于 Gradio 构建的、支持多模态交互的大语言模型测试平台。 它提供了一个统一的图形化界面，让用户可以方便地加载、切换并测试本地和云端的多种大语言模型，支持文本、图像、音频等多种输入和输出形式。

## 核心特性 ✨

  * **统一的测试界面**: 通过 Gradio 构建，提供现代化的 Web UI，支持与不同类型的模型进行聊天交互。
  * **高度模块化与可扩展**:
      * **配置驱动**: 项目的核心逻辑由配置文件驱动。 `model_type.json` 定义了模型的类型和其所需的功能模块，而每个模型目录下的 `config.json` 则包含了该模型的具体加载参数。
      * **插件式加载器**: 通过 `Loader` 模块，可以轻松支持不同类型的模型，如 GGUF, GPTQ, API 模型以及基于 Transformers Pipeline 的模型。
      * **工厂模式**: 使用工厂模式 (`factories`) 为不同类型的模型（如文本生成、文本转音频、图像转文本等）动态生成对应的参数UI组件和输出格式化器。
  * **强大的多模态能力**:
      * **多功能前端**: `FunctionManager` 会根据所选模型的配置，动态切换前端的功能处理器，支持文本、图片和音频的输入和输出。
      * **专用处理器**: 为文本 (`TextOutputHandler`)、图片 (`ImageOutputHandler`) 和音频 (`AudioOutputHandler`) 等不同模态提供专门的处理逻辑。
  * **丰富的模型支持**:
      * **本地模型**: 支持 `llama.cpp` 的 GGUF 格式和 `gptqmodel` 的 GPTQ 量化模型，可充分利用本地计算资源。
      * **API模型**: 内置了对 DeepSeek、Gemini 等多种云端 API 的支持。
      * **Hugging Face模型**: 支持加载标准的 Hugging Face Transformers 模型，特别是通过 `TransformersPipelineLoader` 支持复杂的音频处理模型如 Ultradox。
  * **友好的用户体验**:
      * **动态参数UI**: 界面右侧的参数区域会根据所选模型自动更新，只显示相关的配置选项。
      * **“深度思考”可视化**: 对于支持的模型，可以实时展示其生成回复时的“思考过程”，增强了透明度和趣味性。
      * **样式与布局**: 拥有精心设计的 CSS 样式，确保了美观且响应式的布局。

## 项目结构 📂

```
app/
├── Loader/               # 模型加载与处理核心
│   ├── core/             # 核心抽象，定义接口和基类
│   ├── factories/        # 参数UI和格式化器的工厂
│   ├── formatters/       # 模型输出格式化器
│   └── loaders/          # 具体的模型加载器实现
├── UI/                   # Gradio界面相关
│   ├── components/       # 各模型独立的UI组件
│   ├── function/         # 前端功能模块(文本、音视频)
│   ├── css_loader.py     # CSS加载器
│   ├── handlers.py       # UI事件处理器
│   ├── layout.py         # 主界面布局
│   └── styles.css        # 应用的CSS样式
├── app_settings.py       # 应用全局配置
├── main.py               # 应用主入口
├── model_manager.py      # 模型扫描和管理
├── model_type.json       # 模型类型与功能的映射配置
└── ui.py                 # UI启动器
```

## 工作流程 ⚙️

1.  **启动与扫描**: 执行 `main.py`，应用启动。 `model_manager.py` 会扫描 `MODEL_ROOT_DIRECTORY` (在 `app_settings.py` 中配置) 下的所有模型子目录。
2.  **构建UI**: `ui.py` 调用 `UI/layout.py` 创建 Gradio 界面，并将扫描到的模型列表填充到下拉菜单中。
3.  **用户选择模型**: 用户在下拉菜单中选择一个模型。`UI/handlers.py` 中的 `handle_model_selection_and_load` 函数被触发。
4.  **加载模型**:
      * `UIHandlers` 调用 `model_manager.py` 中的 `load_model_from_info` 函数。
      * `ConfigManager` 根据 `model_type.json` 的配置，确定该模型需要使用哪个 `Loader`（例如 `GGUFLoader`）。
      * 对应的 `Loader` 实例被创建，并执行 `load_model` 方法，将模型加载到内存中。
5.  **多模态交互**:
      * 用户输入文本或上传文件（图片/音频）。
      * `handle_multimodal_chat` 函数根据输入类型和当前模型的能力（由 `FunctionManager` 判断），选择一个功能处理器（如 `ImageOutputHandler`）。
      * 该处理器调用 `generate_model_response` 回调函数。
6.  **生成回复**:
      * 请求再次经过 `ConfigManager`，它会调用对应 `Loader` 的 `generate_response` 方法。
      * `Loader` 将用户的输入（文本、文件路径等）格式化后传递给模型，并以流式的方式 `yield` 回复。
7.  **显示输出**: 回复流被 `UI/function` 中的处理器捕获，并实时更新到 Gradio 的聊天窗口中。

## 如何使用 🚀

1.  **环境准备**:

      * 安装 Python 依赖：`pip install -r requirements.txt` (您需要根据项目中的 `import` 手动创建该文件，主要包括 `gradio`, `torch`, `transformers`, `llama-cpp-python`, `gptqmodel`, `numpy`, `Pillow`, `librosa` 等)。
      * 对于需要 GPU 加速的本地模型，请确保您已正确安装 CUDA Toolkit 并配置好环境。

2.  **模型配置**:

      * 将您的模型文件放入 `model/` 目录下，每个模型一个子目录，例如 `model/MyGGUFModel/`。
      * 在每个模型的子目录中，创建一个 `config.json` 文件，用于定义模型的加载参数。

    **`config.json` 示例 (GGUF模型):**

    ```json
    {
      "model_file": "my-model-Q4_K_M.gguf",
      "chat_format_type": "default",
      "gguf_params": {
        "n_ctx": 4096,
        "n_gpu_layers": -1
      },
      "generation_params": {
         "temperature": 0.7,
         "max_tokens": 4096
      }
    }
    ```

3.  **主配置**:

      * 编辑 `app/model_type.json` 文件，为您的新模型添加一个条目，指定其使用的 `factory` 和 `loader_type`。

    **`model_type.json` 示例:**

    ```json
    {
      "MyGGUFModel": {
        "factory": "Text2TextFactory",
        "function": "text",
        "loader_type": "GGUFLoader"
      },
      "MyAudioModel": {
        "factory": "Audio2TextFactory",
        "function": "audio",
        "loader_type": "TransformersPipelineLoader"
      }
    }
    ```

4.  **启动应用**:

    ```bash
    python app/main.py
    ```

    应用启动后，会在控制台打印出 Gradio 的访问地址。

5.  **清理缓存**: (可选)

      * 如果您修改了 Python 代码，可以运行 `清空缓存.bat` (Windows) 或等效的 Linux/macOS 命令来删除 `__pycache__` 目录，以确保改动生效。

-----
