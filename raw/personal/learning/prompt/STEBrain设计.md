
本文是制作一个用于系统技术知识库的MCP服务，用于支撑各种Agent的调用执行。计划是属于Mysql（or sqlite）+ faiss + langchain1.x 的架构去获取本地文件，飞书文档，飞书群消息等。实现一个轻量级的知识库的管理和使用服务。支持两种方式的使用，建立mcp服务，和直接实现cli（作为轻量级的cli harness)的使用。


#  STEBrain的总体设计

## 1. 前提和背景

