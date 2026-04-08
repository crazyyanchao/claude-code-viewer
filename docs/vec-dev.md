
- 设置禁用实验性功能

src\server\core\claude-code\models\ClaudeCode.ts
CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS: "1",

- 打包启动

docker build -t claude-code-viewer-app .
$env:CCV_PASSWORD="123456"; docker-compose up -d
docker-compose down

