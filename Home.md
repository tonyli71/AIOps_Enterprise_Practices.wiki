# 在 Open WebUI 中通过 MCP（Model Context Protocol）连接 Red Hat AAP 2.7

## 核心思路

核心思想是将 AAP 的 REST API 能力封装为 MCP Server，然后在 Open WebUI 的管理后台注册该 MCP 服务。
由于目前并没有官方直接名为 mcp-server-ansible-aap 的现成包，最稳健的实现方式是使用通用的 MCP Stdio Server 或 SSE Server 来桥接 AAP 的 API。以下是基于你之前 Conda 环境的完整实施步骤：

## 实施步骤

### 第一步：准备 AAP 2.7 访问凭证

1.  **获取 API Token**：
    *   登录 [AAP 2.7 Web Console](https://aap.example.com/api/v2/)。
        
    *   进入 `User Settings -> Tokens`。
        
    *   创建一个新的 Token，赋予最小必要权限（如 Read/Write on Job Templates）。
        
    *   记录 Token 和 AAP 的 Base URL（例如 [https://aap.example.com/api/v2/](https://aap.example.com/api/v2/)）。
        
2.  **验证连通性**：
    *   在运行 Open WebUI 的服务器上测试连通性：
        
        ```bash
        curl -k -H "Authorization: Bearer <YOUR_TOKEN>" https://<AAP_URL>/api/v2/ping/
        ```
        

### 第二步：创建 AAP MCP Server 脚本

1.  **安装依赖**：
    *   在你的 Conda 环境中安装 MCP SDK 和其他依赖项：
        
        ```bash
        conda activate open-webui
        pip install mcp pydantic requests
        ```
        
2.  **创建脚本** `/opt/mcp-servers/aap_mcp_server.py`：
    *   以下是一个简单的 Python 脚本示例，作为 MCP Server 将自然语言请求转换为 AAP API 调用。
        
        ```python
        import sys
        import json
        import requests
        from mcp.server import Server
        from mcp.types import TextContent, Tool
        from pydantic import BaseModel
        
        # 配置 AAP 信息
        AAP_URL = "https://<YOUR_AAP_IP>/api/v2"
        AAP_TOKEN = "<YOUR_AAP_TOKEN>"
        VERIFY_SSL = False  # 如果是自签名证书设为 False
        
        app = Server("aap-mcp-server")
        
        class RunJobTemplateArgs(BaseModel):
            template_id: int
            extra_vars: dict = {}
        
        @app.list_tools()
        async def list_tools() -> list[Tool]:
            return [
                Tool(
                    name="run_aap_job_template",
                    description="Trigger a Job Template in Red Hat AAP 2.7",
                    inputSchema=RunJobTemplateArgs.model_json_schema(),
                ),
                Tool(
                    name="list_aap_job_templates",
                    description="List available Job Templates in AAP",
                    inputSchema={},
                )
            ]
        
        @app.call_tool()
        async def call_tool(name: str, arguments: dict) -> list[TextContent]:
            headers = {
                "Authorization": f"Bearer {AAP_TOKEN}",
                "Content-Type": "application/json"
            }
        
            if name == "list_aap_job_templates":
                resp = requests.get(f"{AAP_URL}/job_templates/", headers=headers, verify=VERIFY_SSL)
                resp.raise_for_status()
                data = resp.json()
                # 简化返回结果，只保留名称和 ID
                templates = [{"id": t['id'], "name": t['name']} for t in data['results']]
                return [TextContent(type="text", text=json.dumps(templates, indent=2))]
        
            elif name == "run_aap_job_template":
                template_id = arguments.get("template_id")
                extra_vars = arguments.get("extra_vars", {})
        
                payload = {"extra_vars": extra_vars}
                resp = requests.post(f"{AAP_URL}/job_templates/{template_id}/launch/",
                                     headers=headers,
                                     json=payload,
                                     verify=VERIFY_SSL)
                resp.raise_for_status()
                job_data = resp.json()
                return [TextContent(type="text", text=f"Job launched successfully. Job ID: {job_data.get('id')}, Status: {job_data.get('status')}")]
        
            else:
                raise ValueError(f"Unknown tool: {name}")
        
        if __name__ == "__main__":
            from mcp.server.stdio import stdio_server
            import asyncio
            asyncio.run(app.run(stdio_server()))
        ```
        

### 第三步：在 Open WebUI 中注册 MCP Server

1.  **登录 Open WebUI 管理员账号**。
    
2.  **进入** `Admin Panel -> Settings -> External Tools` **(或** `MCP Servers`**，取决于版本)**。
    
3.  **点击** `Add Connection` **或** `Add MCP Server`。
    
4.  **选择类型：Stdio (因为我们的脚本是通过标准输入输出通信的)**。
    
5.  **填写配置**：
    *   Name: RedHat-AAP-27
        
    *   Command: `/home/youruser/miniconda3/envs/open-webui/bin/python`
        
    *   Args: `/opt/mcp-servers/aap_mcp_server.py`
        
    *   Env (可选): 如果不想硬编码 Token，可以在此处添加环境变量 AAP_TOKEN 和 AAP_URL，并在脚本中通过 `os.environ` 读取。
        
6.  **点击 Save 并等待