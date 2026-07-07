# AgentLearning

# Environment
```
pip install --upgrade pip 
pip install requests tavily-python openai python-dotenv
```
我运行这个项目目前用的是本地的模型`qwen3.5:2b`，所以先整一个本地的模型吧，或者你用api也行
```
ollama run qwen3.5:2b
```

复制 `.env.example` 为 `.env`，然后把自己的真实配置写进 `.env`。

`TAVILY_API_KEY` 获取方式：打开 [Tavily Platform](https://app.tavily.com/)，注册或登录后，在 dashboard 中复制自己的 API key，填到 `.env` 里的 `TAVILY_API_KEY=` 后面。

# Run
```
python -m src.agent
```