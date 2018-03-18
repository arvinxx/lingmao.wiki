## 目录结构

```
├── mock                     # 本地模拟数据
├── public                   # 静态资源
│   └── favicon.png          # Favicon
├── src                      # 前端页面源代码
│   ├── assets               # 本地静态资源
│   ├── common               # 应用公用配置，如导航信息
│   ├── components           # 业务通用组件
│   ├── e2e                  # 集成测试用例
│   ├── layouts              # 通用布局
│   ├── models               # dva model
│   ├── pages                # 业务页面入口和常用模板
|   │   ├── document.ejs     # HTML 入口模板
│   ├── services             # 后台接口服务
│   ├── utils                # 工具库
│   ├── styles               # 全局样式配置
│   ├── g2.js                # 可视化图形配置
│   ├── theme.js             # 主题配置
│   ├── global.less          # 全局样式
├── tests                    # 测试工具
├── storybook                # storybook 组件开发环境
│   ├── config               # storybook 配置文件
│   ├── index.js             # storybook 启动文件
├── README.md
└── package.json
```

## Component 文件规范
Component 文件夹结构如下
```
├── components               # 组件文件夹入口     
│   ├── index.js             # component 启动文件
│   ├── componentA           # 组件 A
│   │   ├── index.jsx        # 组件 A 入口文件
│   │   ├── styles.less      # 组件 A 样式文件
│   ├── componentB           # 组件 B
│   │   ├── index.jsx        # 组件 B 入口文件
│   │   ├── styles.less      # 组件 B 样式文件
│   │   ├── part1.jsx        # 组件 B 中的部件 1
│   │   ├── part1.less       # 部件 1 的样式文件
│   ├── componentC           # 组件 C
```

components 的入口文件 index.js 结构如下：
```js
import _A from './componentA';
import _B from './componentB';
import _C from './componentC';

export const A = _A;
export const B = _B;
export const C = _C;
```

写业务页面时，引用方式如下:
```js
import { A, B , C } from '../../components'
```