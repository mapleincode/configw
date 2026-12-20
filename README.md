# ConfigW

轻量级 Node.js 配置加载模块：从项目目录自动读取 `config` / `local_config` 配置文件（js/json），合并后直接挂载到模块对象上按属性访问，支持点路径取值与热重载。

## 安装

```bash
npm install git+ssh://git@git.vvcat.cn:private-module/configw.git --save
# 或
npm install git+ssh://git@github.com:mapleincode/configw.git --save
```

## 快速使用

```js
'use strict';

const config = require('configw');

const aa = config.aa;
const bb = config.bb;
```

其中 `aa`、`bb` 为配置文件里导出的顶层键。

## 配置加载规则

配置根目录由环境变量 `CONFIGW_ROOT_PATH` 指定，未设置时使用 `process.cwd()`。

按以下顺序加载并合并（后者覆盖前者的同名顶层键；值为 null/undefined 的键不会覆盖已有值）：

1. `config.js`
2. `config.json`
3. `config/index.js`
4. `config/index.json`
5. `config/` 目录下的其他 `*.js` / `*.json` 文件（文件名作为顶层键，如 `config/db.js` 挂载为 `config.db`；`index.js`/`index.json` 除外）
6. `local_config.js` / `local_config.json` / `local_config/index.*` / `local_config/` 目录，规则同上

文件不存在时静默跳过，不会报错。

### 本地敏感配置

数据库口令、token 等敏感项建议放在 `local_config.js`（或 `local_config/` 目录）中，并将该文件加入 `.gitignore`，不入库、不随包分发；仓库中只提交不含真实凭据的 `config.js` 默认值。也可以通过 `CONFIGW_ROOT_PATH` 指向项目外的私有配置目录：

```bash
CONFIGW_ROOT_PATH=/path/to/private/config node app.js
```

## API

### 属性访问

所有配置顶层键直接挂载在模块对象上：

```js
const config = require('configw');
config.db;        // config/db.js 或 config.js 中的 db 字段
config.redis;
```

### config.get(key)

按点路径读取嵌套配置，不存在时返回 `undefined`：

```js
config.get('db.mysql.host');
config.get('redis.port');
```

### config.remount()

重新读取配置文件并刷新挂载的属性（配置热重载）：

```js
config.remount();
```

### 自定义根目录实例化

```js
const ConfigW = require('configw/lib/configw');
const conf = new ConfigW('/path/to/config-dir');
conf.get('aa');
```

## 安全说明

内部合并函数已做原型污染防护：合并时自动跳过 `__proto__`、`constructor`、`prototype` 等危险键，配置文件中的此类键不会污染对象原型。

## 备注

- 配置文件通过 `require` 加载，js 文件需使用 `module.exports` 导出对象。
- 仅支持 `.js` 与 `.json` 两种扩展名。