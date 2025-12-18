SuperTiKu-API
超星学习通/智慧树等多平台答题接口（OCS 兼容）
轻量级题库 API，支持单选、多选、判断、填空，开箱即用。

## 👥 QQ群：1074081858

⚡ OCS 配置

将以下配置加入你的 OCS 项目：

```json
[
  {
    "name": "Super题库",
    "url": "https://tk.xxtmooc.com/api/q/v1",
    "method": "POST",
    "type": "GM_xmlhttpRequest",
    "contentType": "json",
    "headers": { "Content-Type": "application/json" },
    "data": {
    "question": "${title}",
    "options": { "handler": "return (env) => env.options?.split('\\n')" },
    "token": "pEnkGq0muO4X9LPY",
    "type": {
    "handler": "return (env) => env.type === 'single' ? 0 : env.type === 'multiple' ? 1 : env.type === 'completion' ? 4 : env.type === 'judgement' ? 3 : undefined"
    }
    },
    "handler": "return (res) => res.code === 200 ? [undefined, res.data] : [res.msg, undefined]"
  }
]
```



