# LanzouAPI

蓝奏云分享链接解析 API，支持输出最终直链或直接跳转下载。

<a href="https://github.com/hanximeng/LanzouAPI/archive/refs/heads/master.zip">下载源码</a>

## 特性

- 支持单文件分享链接解析
- 支持带密码的文件分享链接
- 传入文件夹分享链接时，自动解析目录中的第一个文件
- 支持输出最终直链，或直接跳转下载
- 自动处理蓝奏云验证与 CDN 直链验证
- 解析结果默认缓存 15 分钟，可减少重复请求

## 部署

将 `index.php` 上传到支持 PHP 和 cURL 扩展的服务器或虚拟主机即可访问。首次解析成功后会在同级目录自动创建 `cache` 目录，请确保 PHP 有写入权限。

缓存目录、缓存时间等配置位于 `index.php` 顶部。

## 使用方法

接口通过 GET 参数调用：

| 参数 | 必填 | 说明 |
| --- | --- | --- |
| `url` | 是 | 蓝奏云分享链接（文件或文件夹） |
| `pwd` | 否 | 分享密码 |
| `type` | 否 | 传 `down` 时直接跳转到下载地址 |
| `n` | 否 | 自定义下载文件后缀，例如 `n=zip` |

### 输出直链（JSON）

单文件：

```
?url=https://www.lanzouq.com/iGNHA6th9cd
```

带密码：

```
?url=https://www.lanzouq.com/i42Xxebssfg&pwd=1234
```

文件夹（自动解析目录中的第一个文件）：

```
?url=https://lolso1.lanzouu.com/b01d6zw7ta
```

返回示例：

```json
{
    "code": 200,
    "msg": "解析成功",
    "name": "示例文件.zip",
    "filesize": "10.5 M",
    "desc": "文件描述内容",
    "downUrl": "https://example.com/file/xxx.zip"
}
```

返回字段：`name` 文件名、`filesize` 文件大小、`desc` 文件描述、`downUrl` 下载直链。传入文件夹链接时，返回的是目录中第一个文件的名称、大小、描述和直链。

失败时返回 `code=400` 和 `msg` 错误信息。

解析结果默认缓存 15 分钟，命中缓存时会额外返回 `"fromCache": true`。

### 直接下载

在参数中追加 `type=down`，解析成功后直接 302 跳转到下载地址：

```
?url=https://www.lanzouq.com/iGNHA6th9cd&type=down
?url=https://www.lanzouq.com/i42Xxebssfg&type=down&pwd=1234
?url=https://lolso1.lanzouu.com/b01d6zw7ta&type=down
```

### 自定义后缀

```
?url=https://www.lanzouq.com/iGNHA6th9cd&n=zip
```

## 说明

- 本服务仅做链接解析，不存储和代理文件内容。
- 仅支持文件或文件夹分享链接，不支持带子目录的批量解析。
- 因调用量过大导致服务器 IP 被屏蔽，不再提供示例站点，请自行搭建相关服务。
