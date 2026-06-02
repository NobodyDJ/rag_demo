# RAG Demo

扫地机器人智能客服 RAG 示例项目，使用 Streamlit 提供聊天界面，LangChain Agent 调用通义千问模型、DashScope Embeddings 和本地 Chroma 向量库。

## 运行步骤

1. 创建并激活虚拟环境。

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. 安装依赖。

```powershell
python -m pip install -r requirements.txt
```

如果下载较慢，可以使用国内镜像：

```powershell
python -m pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

3. 配置环境变量。

复制 `.env.example` 为 `.env`，填写 DashScope API Key：

```text
DASHSCOPE_API_KEY='你的 DashScope API Key'
```

4. 启动应用。

```powershell
streamlit run app.py
```

默认访问地址：

```text
http://localhost:8501
```

## 项目结构

- `app.py`：Streamlit 聊天页面入口。
- `agent/`：LangChain Agent、工具和中间件。
- `rag/`：RAG 检索服务和 Chroma 向量库封装。
- `model/`：模型工厂，负责加载 `.env` 并创建通义模型和 embedding 模型。
- `config/`：模型、向量库、prompt 和外部数据配置。
- `prompts/`：系统提示词、RAG 总结提示词、报告提示词。
- `data/`：知识库文档和外部 CSV 数据。
- `chroma_db/`：本地 Chroma 向量库数据。
