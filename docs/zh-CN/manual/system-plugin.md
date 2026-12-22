# 系统插件 <Badge type="tip" text="DPanel Version >= 1.11.4" />

插件是 DPanel 的一种功能扩展方式，用于承载非通用功能及接入第三方应用，让用户可以按需安装，保持主程序精简。

插件主要通过以下三部分实现：

- `Compose`：用于编排及运行插件所需的容器和服务，实现插件的安装、更新及卸载。
- `配置表单`：用于配置创建容器时所需的环境变量。系统提供了多种预设的表单类型，方便插件开发者快速构建可视化配置界面。
- `微前端`：将插件的前端页面集成到 DPanel 系统中，并通过 `Bridge` 和 `SDK` 实现插件与面板之间的数据交互及功能调用。

## 插件来源 {#upload}

- **官方商店**：DPanel 内置的官方商店收录了一些常用插件，点击【同步远端】即可获取最新的插件列表。
- **本地上传**：适合按需开发插件，扩展面板功能，也可以安装官方商店未收录的第三方插件。

### AI 辅助开发

:::tip

安装一次即可在其他项目中使用。如果 Codex 未识别新安装的 Skill，请重启 Codex。
:::


使用 DPanel 提供的 `dpanel-plugin-dev` Skill，你可以直接在 Codex 中描述需求，开发新插件或将已有项目改造成插件，无需事先熟悉插件协议，也无需手动克隆插件仓库。

##### 安装 Skill

:::code-group

```text [在 Codex 对话框中输入以下内容：]
$skill-installer https://github.com/DPanel-dev/plugin/tree/main/.agents/skills/dpanel-plugin-dev
```
:::

##### 开发插件



:::code-group

```text [在 Codex 对话框中输入以下内容：]
$dpanel-plugin-dev 帮我开发一个基于 rclone 管理插件，支持填写容器名，备份全部的挂载目录远程。
```
:::

## 开发规范

:::tip
[**dp-demo**](https://github.com/DPanel-dev/plugin/tree/main/dp-demo) 是 DPanel 官方提供的示例插件。你可以对照示例了解以下配置项的用法。
:::

### 目录结构

每个插件使用一个独立的目录，目录名与 `plugin.name` 保持一致。插件目录下必须包含以下两个文件：

- [manifest.yaml](https://github.com/DPanel-dev/plugin/blob/main/dp-demo/manifest.yaml)：配置插件的基本信息、表单及页面入口。
- [docker-compose.yaml](https://github.com/DPanel-dev/plugin/blob/main/dp-demo/docker-compose.yaml)：编排插件所需的容器及服务。

### 配置信息 `manifest.yaml`

#### 基本信息 `plugin`

| 字段 | 多语言 | 说明 |
| --- | --- | --- |
| name | 否 | 插件标识，格式为 命名空间-插件名 或 命名空间_插件名，例如 dp-demo。命名空间用于区分不同的插件开发者，建议使，本地上传的插件标识不能以 `dp-` 或是  `dp_` 开头。|
| version | 否 | 插件版本号，例如 1.0.0 |
| defaultLang | 否 | 默认语言，支持完整标识及简写，默认为 zh |
| title | 是 | 插件名称。未匹配时使用默认语言的名称，仍未匹配时使用插件标识 |
| logo | 否 | 插件图标，例如 image://logo.png |
| description | 是 | 插件简介，未匹配时不显示 |
| readme | 是 | 插件详情，未匹配时不显示 |
| tags | 否 | 分类标签 |
| website、github、document | 否 | 官网、GitHub 仓库及使用文档地址 |

#### 配置表单 `form`

面板根据以下字段生成安装表单，用于配置创建容器时所需的环境变量。

| 字段 | 多语言 | 说明 |
| --- | --- | --- |
| name | 否 | 环境变量名，不能重复 |
| label | 是 | 表单项名称。未匹配时使用默认标签，没有默认标签时使用环境变量名 |
| description | 是 | 表单项说明，未匹配时不显示提示 |
| type | 否 | 表单类型，支持 text、textarea、number、password、select、color、datetime |
| default | 否 | 默认值 |
| required | 否 | 是否必填 |
| values、multiple | 否 | 类型为 select 时，分别设置下拉选项及是否允许多选 |
| span | 否 | 表单项宽度，一行共 24 格，默认占 12 格 |

#### 页面接入 `view`

一个插件可以配置多个入口菜单，每个菜单对应一个独立的页面入口。

| 字段 | 多语言 | 说明 |
| --- | --- | --- |
| name | 否 | 页面标识，同一插件中不能重复 |
| title | 是 | 菜单名称，未匹配时使用面板默认的入口文案 |
| type | 否 | 页面加载方式，支持 `iframe` 和 `wujie` |
| entry | 否 | 页面入口地址，详见[统一入口](#统一入口) |

### 容器编排 `docker-compose.yaml`

插件的容器编排遵循 Docker Compose 规范。构建及部署时，DPanel 会将配置表单中设置的环境变量原样传递给 Compose。

### 统一入口

你可以通过 `view` 中的 `entry` 字段指定插件页面的访问方式。

| 连接方式 | 地址示例 | 端口映射 | 面板认证 |
| --- | --- | --- | --- |
| HTTP / HTTPS | http://192.168.1.10:8080 | 需要 | 不支持 |
| TCP | tcp://server:80 | 无需 | 支持 |
| Unix Socket | unix://server/run/app.sock | 无需 | 支持 |

**直接访问**

将插件容器的端口映射到宿主机，浏览器通过 HTTP 或 HTTPS 直接访问插件页面。登录认证及访问权限由插件自行管理。

**统一入口**

:::tip
使用统一入口时，插件容器内需安装 `socat` 工具，页面中的静态资源及接口地址请使用相对路径。
:::

DPanel 通过 TCP 或 Unix Socket 代理访问插件容器内部的服务，并复用面板的登录认证。

示例中的 `server` 为 `docker-compose.yaml` 中定义的服务名，`80` 为容器内部端口，`/run/app.sock` 为容器内的套接字路径。

### 多语言支持

:::tip
在 `manifest.yaml` 中，支持多语言的字段可以使用完整语言标识或简写。两种写法可以混用，无需配置所有语言。未声明多语言时，默认识别为 `plugin.defaultLang` 指定的语言。
:::

| 语言 | 完整标识 | 简写 | 推荐写法 |
| --- | --- | --- | --- |
| 简体中文 | zh-CN | zh | zh |
| 繁体中文 | zh-TW | 不支持 | zh-TW |
| 英文 | en-US | en | en |
| 日文 | ja-JP | ja | ja |
| 西班牙文 | es-ES | es | es |
| 法文 | fr-FR | fr | fr |

### 资源引用

| 协议 | 说明 |
| --- | --- |
| image:// | 引用插件目录中的 PNG 图标 |
| markdown-file:// | 引用插件目录中的 Markdown 说明文件 |
| markdown:// | 直接填写 Markdown 内容 |

### Bridge SDK

DPanel 通过 `Bridge` 加载插件页面并与插件通信。你可以在插件中使用 [Plugin SDK](https://github.com/DPanel-dev/plugin-sdk) 获取面板的语言、主题等信息，也可以调用文件下载、复制文本等功能。
