# Open WebUI对接Red Hat AAP 2.7（Ansible Automation Platform 2.7）适配指南

  

## 前置依赖准备

*   确保Open WebUI服务正常运行且处于Conda环境部署版本。
    
*   获取可访问AAP 2.7集群的管理员权限或API调用权限账号。
    
*   在Open WebUI中启用MCP（Model Context Protocol）功能，确保服务支持MCP服务注册。
    

## AAP 2.7 侧配置

1.  **生成API访问凭证**
    *   登录AAP 2.7 Web控制台，进入「用户设置」→「令牌管理」。
        
    *   创建具有admin或项目执行权限的OAuth2令牌并记录TOKEN值。
        
    *   确认AAP 2.7的API入口地址，默认格式为 `https://<your-aap-ip>/api/v2/`。
        
2.  **配置API访问白名单**
    *   在AAP 2.7「系统设置」中，将Open WebUI服务器IP加入API访问白名单。
        
    *   关闭AAP侧的CSRF保护对MCP服务的限制，避免API调用被拦截。
        
3.  **验证API连通性**
    *   在Open WebUI所在服务器执行测试命令以确认网络和凭证有效：
        
        ```bash
        curl -H "Authorization: Bearer <你的AAP_TOKEN>" \
        https://<your-aap-ip>/api/v2/ping/
        ```
        
    *   正常JSON响应表示连通性正常。
        

## Open WebUI侧MCP服务配置

1.  **安装MCP AAP适配服务**
    *   在Conda环境中，安装适配AAP 2.7的MCP服务包：
        
        ```bash
        conda activate open-webui
        pip install mcp-server-ansible-aap
        ```
        
2.  **编写MCP服务配置文件**
    *   创建 `mcp_aap_config.json` 文件，并填入AAP连接信息如下所示：
        
        ```json
        {
          "mcpServers": {
            "redhat-aap-27": {
              "command": "mcp-server-ansible-aap",
              "args": [
                "--aap-api-url", "https://<your-aap-ip>/api/v2/",
                "--aap-token", "<你的AAP_TOKEN>",
                "--verify-ssl", "false"
              ]
            }
          }
        }
        ```
        
    *   若使用自签名证书，可将 `--verify-ssl` 设置为 `false` 以避免证书校验失败。
        
3.  **重启Open WebUI服务加载配置**
    
    ```bash
    sudo systemctl restart open-webui.service
    ```
    

## 功能验证与使用

1.  **登录Open WebUI后台**
    
2.  **进入「MCP服务管理」页面，确认redhat-aap-27服务状态显示为已连接。**
    
3.  **在对话界面直接发送指令调用AAP 2.7的自动化能力：**
    *   "列出AAP 2.7中所有可用的作业模板"
        
    *   "触发名为deploy-rhel-server的作业模板，传入参数hosts=192.168.1.100"
        
    *   "查询最近24小时AAP上所有自动化任务的执行状态"
        

## 关键注意事项

*   建议在AAP侧创建专用的服务账号，并仅分配必要的最小权限以避免使用管理员令牌直接对接。
    
*   定期轮换AAP的API令牌，防止凭证泄露导致集群被非法操作。
    
*   如遇到MCP服务连接失败问题，请查看Open WebUI的日志排查具体报错：`sudo journalctl -u open-webui.service -f`
    

是否需要我为你生成一份可直接替换参数的完整MCP配置文件和AAP权限最小化配置清单？

## 使用自定义Python脚本对接Red Hat AAP 2.7

### 第一步：准备 AAP 2.7 访问凭证

1.  **获取 API Token**
    *   登录 AAP 2.7 Web Console。
        
    *   进入「用户设置」→「令牌管理」。
        
    *   创建一个新的 Token，赋予最小必要权限（如 Read/Write on Job Templates）。
        
    *   记录 Token 和 AAP 的 Base URL（例如 `https://aap.example.com/api/v2/`）。
        

### 第二步：创建 AAP MCP Server 脚本

1.  **安装依赖**
    
    ```bash
    conda activate open-webui
    pip install mcp pydantic requests
    ```
    
2.  **编写脚本** `/opt/mcp-servers/aap_mcp_[server.py]`
    
    ```python
    import sys
    import json
    import requests
    from mcp.server import Server
    from mcp.types import TextContent, Tool
    from pydantic import BaseModel
    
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

1.  **登录 Open WebUI 管理员账号。**
    
2.  进入「Admin Panel」->「Settings」->「External Tools」(或「MCP Servers」，取决于版本)。
    
3.  点击「Add Connection」或「Add MCP Server」。
    
4.  选择类型：Stdio (因为我们的脚本是通过标准输入输出通信的)。
    
5.  填写配置：
    *   Name: RedHat-AAP-27
        
    *   Command: `python /opt/mcp-servers/aap_mcp_[server.py]`
        
    *   Env (可选): 如果不想硬编码 Token，可以在此处添加环境变量 AAP_TOKEN 和 AAP_URL，并在脚本中通过 os.environ 读取。
        
6.  点击「Save」并等待状态变为「Connected」。
    

### 第四步：验证与使用

1.  在聊天界面，确保启用了 RedHat-AAP-27 工具。
    
2.  发送测试指令：
    *   "列出 AAP 中所有的作业模板"
        
    *   "运行 ID 为 5 的作业模板，传入变量 target_host=web01"
        

## 替代方案：使用现有通用 MCP HTTP/SSE 桥接

### 获取 AAP 的 Swagger JSON

*   通常位于 `https://<AAP_URL>/api/v2/swagger.json`。
    

### 使用 mcp-proxy 或类似工具

*   有些社区工具可以将 OpenAPI 规范直接转换为 MCP Server。
    
*   在 Open WebUI 中添加 HTTP 类型的 MCP：
    *   URL: 指向运行中的 MCP HTTP Server 地址。
        

## 常见问题排查

### SSL 证书错误

*   如果 AAP 使用自签名证书，确保在 Python 脚本中设置 `verify=False`，或在系统级别信任该证书。
    
*   权限不足：确保 AAP Token 拥有对 Job Templates 的 execute 权限。
    
*   Conda 环境路径问题：在 Open WebUI 的 MCP 配置中，Command 必须指向 Conda 环境内的 Python，否则可能找不到 mcp 模块。可以使用 `which python` 在激活环境后获取路径。
    
*   日志查看：如果连接失败，查看 Open WebUI 的后端日志：
    
    ```bash
    sudo journalctl -u open-webui.service -f
    ```
    

通过这种方式，你可以让 LLM 直接操作 AAP 2.7，实现自然的自动化运维交互。