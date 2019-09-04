# 框架升级简介

## 升级JDK支持
最小支持JDK8.0，Servlet3.0（应用服务器支持）
## 全面升级第三方技术框架到新的版本
1. spring-->5.1.x.RELEASE
1. sturts -->  spring MVC 5.1.x.RELEASE
1. hibernate-->5.2.12.Final
1. Other -> 依赖的对应升级
1. 通过注解代替配置文件，包括spring，hibernate的配置
## 重新进行模块划分
1. skyszfw-pom，所有项目的父pom项目，定义公用控件和第三方依赖
1. skyszfw-utils，公用Utils类
1. skyszfw-domain，实体类基类项目
1. skyszfw-service,包括了service，dao基类和公用方法及实现
1. skyszfw-web，最简单的web基础，包括portal和基础配置等功能
1. skyszfw-schedule，任务调度quazrt
1. skyszfw-activiti，流程引擎
1. skyszfw-interface，接口平台
1. skyszfw-report，报表模块
## 前端升级
1. 兼容现代浏览器（chrome、edge、firefox、360极速模式等）
1. 抛弃jsp，前端页面静态化，通过html页面完成
1. 前段框架升级，淘汰Extjs，prototype，整体采用dhtmlx，升级到dhtmlx5 professional版本，引入jquery做补充。页面布局采用dhtmlx的Layout完成。
1. 整体采用多标签模式，支持多菜单同时操作
1. 图标集成 Font Awesome