# uni-app 分包异步化构建插件 (Vue2)

[![uni-app](https://img.shields.io/badge/uni--app-Vue2-42b983.svg)](https://uniapp.dcloud.net.cn/)
[![WeChat](https://img.shields.io/badge/MiniProgram-WeChat-07c160.svg)](https://developers.weixin.qq.com/miniprogram/dev/framework/subpackages/async.html)
[![Alipay](https://img.shields.io/badge/MiniProgram-Alipay-1677FF.svg)](https://opendocs.alipay.com/mini/057ht3?pathHash=05a244b0)

基于 uni-app (Vue2) 的小程序分包异步化底层编译解决方案。通过编写 Custom Webpack Loader 与 Babel AST 转换逻辑，拦截并修改 `@dcloudio/webpack-uni-mp-loader` 和 `@dcloudio/uni-cli-shared` 的底层编译流程。

本方案支持微信小程序、支付宝小程序，旨在彻底解决大型业务小程序主包体积受限、以及跨分包跨包引用组件时繁琐的配置与维护痛点。

## 背景

在大型小程序业务开发中，随着代码量的增加，主包体积往往容易逼近或超出 2MB 的物理限制。微信和支付宝小程序官方均提供了[分包异步化](https://developers.weixin.qq.com/miniprogram/dev/framework/subpackages/async.html)特性，允许跨分包引用组件，但在 uni-app (Vue2) 的默认编译流程中，开发者面临以下痛点：

1. **编译依赖检查阻断**：在 Vue 单文件中直接跨包引用组件会导致 Webpack 抛出模块找不到的编译错误。
2. **繁琐的 JSON 依赖配置**：为使分包异步化生效，除了外层页面/组件，还需要在原生 `usingComponents` 和 `componentPlaceholder` 中手动配置跨包组件及对应的占位符（如 `view`）。这导致视图模板与 JSON 配置分离，维护成本高且极易遗漏配置导致线上白屏。

本插件核心诉求是：开发者仅需在 Vue 单文件组件的 `<script>` 中声明 `asyncCustomComponents`，即可在编译构建阶段全自动完成跨分包组件的依赖隐式引入、原生 JSON `usingComponents` 合并以及 `componentPlaceholder` 的占位符生成。

## 工作原理

方案通过 `patch-package` 为 uni-app 的核心编译包提供补丁：

1. **AST 转换 (`@dcloudio/webpack-uni-mp-loader`)**：
   - 在 Vue SFC 编译解析阶段，拦截对 `<script>` 的处理流程。
   - 提取开发者配置的 `asyncCustomComponents` AST 节点。
   - 动态向代码块头部注入对应的 ES6 `import` 语句（以通过 Webpack 及 Vue 的依赖合法性检查），并自动挂入 Vue 组件实例化配置的 `components` 对象中。

2. **小程序配置生成 (`@dcloudio/uni-cli-shared`)**：
   - 拦截并扩展原生 `.json` 配置生成流程 (`generate-json.js`)。
   - 提取拦截到的 `asyncCustomComponents` 组件列表，自动合入原生的 `usingComponents` 字段。
   - 自动在配置同级批量生成 `"componentPlaceholder": { "组件名": "view" }`，实现对未下载分包的跨包组件的默认占位。

## 使用方式

无需手动维护外部的 `.json` 配置文件，只需在 Vue 组件内部定义需要跨包加载的组件路径：

```vue
<template>
  <view>
    <!-- 正常使用跨分包组件，加载期间自动展示 view 占位 -->
    <add-roster-dialog />
  </view>
</template>

<script>
export default {
  // 编译期全自动拦截，注入 import 与小程序 JSON 占位符
  asyncCustomComponents: {
    'add-roster-dialog': '/appletCommonPackage/pages/employmentAttendanceRoster/components/addRosterDialog',
  },
  data() {
    return {}
  },
}
</script>
```

## 核心代码结构

```text
├── patches/
│   ├── @dcloudio+uni-cli-shared+2.0.0-31920210514002.patch          # JSON 配置拦截与 generate-json 补丁
│   └── @dcloudio+webpack-uni-mp-loader+2.0.0-31920210514002.patch   # Webpack AST 解析与依赖注入补丁
├── scripts/
│   └── patch-package-init.js                                        # postinstall 自动化补丁挂载脚本
└── package.json                                                     # npm 生命周期指令与测试入口
```

## 适用场景

- 使用 uni-app 框架构建的大型/超大型企业级微信、支付宝小程序。
- 主包体积告急，需要将大量的复杂组件沉淀到公共独立分包中，交由主包或其他业务分包进行跨包依赖加载。
