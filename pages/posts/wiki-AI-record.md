---
title: AI相关术语（不定期更新...）
date: 2026-12-23
categories: 计算机Wiki
tags: 
 - AI
 - LLM
excerpt_type: html
---

## 前言
本文目前仅作为草稿，完善时间待定






## 正文
### Large Model（大模型）
> 参见 [人工智能大模型_百度百科](https://baike.baidu.com/item/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E5%A4%A7%E6%A8%A1%E5%9E%8B/63800799?fromtitle=%E5%A4%A7%E6%A8%A1%E5%9E%8B&fromid=63685028)  

又称 `人工智能大模型` ，是指由人工神经网络构建的一类具有大量参数的人工智能模型  






### LLM（大语言模型）
> 参见 [大语言模型（使用大量文本数据训练的深度学习模型）_百度百科](https://baike.baidu.com/item/%E5%A4%A7%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/62884793)  

英文全称：`Large Language Model`  
是指使用大量文本数据训练的深度学习模型，使得该模型可以生成自然语言文本或理解语言文本的含义  





### PLM（预训练语音模型）
> 参见 [预训练语言模型（一种通过大规模文本训练的人工智能模型）_百度百科](https://baike.baidu.com/item/%E9%A2%84%E8%AE%AD%E7%BB%83%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B/68662487)  

是一种通过大规模无标注文本数据进行训练的人工智能模型，旨在学习通用的语言表示，是自然语言处理领域的关键技术  






### ChatBot（聊天机器人）
> 参见 [聊天机器人（计算机程序）_百度百科](https://baike.baidu.com/item/%E8%81%8A%E5%A4%A9%E6%9C%BA%E5%99%A8%E4%BA%BA/1052902)  

是经由对话或文字进行交谈的计算机程序。能够模拟人类对话，通过图灵测试  

> [人工神经网络（适用于模式分类领域的技术）_百度百科](https://baike.baidu.com/item/%E4%BA%BA%E5%B7%A5%E7%A5%9E%E7%BB%8F%E7%BD%91%E7%BB%9C/382460?fromModule=lemma_innerlink)  




#### CoT（思维链）
> 参见 [思维链_百度百科](https://baike.baidu.com/item/%E6%80%9D%E7%BB%B4%E9%93%BE/64991721)  

英文全称：`Chain of Thought`  
是一种通过分步骤逻辑推理提升大语言模型解决复杂问题能力的技术，由 `Jason Wei` 等人于 `2022年` 首次提出  




#### Prompt（提示词）
> 参见 [Prompt（AI模型提示词）_百度百科](https://baike.baidu.com/item/prompt/63555856)  

是人工智能领域用于引导AI模型生成输出的指令或关键词句，在自然语言处理和大模型中承担输入信息上下文与参数传递的核心功能  


##### System Prompt（系统提示词）
在 `2023年4月` 前后，`中国大陆地区` 开始涌现一批“AI应用”（如“AI写作助手”、“AI翻译官”等）  

> Tips：  
> 1.对于“AI应用”，目前似乎没有明确的规范命名  
> 2.“AI应用”通常都是通过不同的 `系统提示词` 来实现相关功能的  


##### User Prompt（用户提示词）



##### Assistant Prompt（助手提示词）


##### Prompt Engineering（提示词工程）
> 参见 [提示词工程_百度百科](https://baike.baidu.com/item/%E6%8F%90%E7%A4%BA%E8%AF%8D%E5%B7%A5%E7%A8%8B/65017975?fromModule=lemma_innerlink)  

又称 `指令工程` 、 `提示工程` 、 `提示模板工程`  
是一种通过优化输入文本提升生成式人工智能模型输出质量的技术，其核心在于设计精准提示词以引导模型准确捕捉用户需求  





### Workflow（工作流）
> 参见 [工作流（智能体技术中的一种自动化流程范式）_百度百科](https://baike.baidu.com/item/%E5%B7%A5%E4%BD%9C%E6%B5%81/67902972)  

指的是一种自动化流程范式。它通过将复杂的业务流程拆解为一系列标准化、可自动执行的步骤序列，并由AI智能体协同完成，从而实现任务处理的智能化与自动化  





### Agent（智能体）
> 参见 [智能体（人工智能领域中的概念）_百度百科](https://baike.baidu.com/item/%E6%99%BA%E8%83%BD%E4%BD%93/9446647)  

又称 `代理` ，是指能够感知环境并采取行动以实现特定目标的代理体。它可以是软件、硬件或一个系统，具备自主性、适应性和交互能力  



#### Function Calling（函数调用）
由 `OpenAI` 于 `2023年6月` 发布，该功能使得模型在通过专门训练后，能稳定输出标准格式的工具调用请求  



#### LRM（推理模型）
> 参见 [推理模型（一类能通过多步分解、反思、自我纠错和增加推理时计算来提高复杂任务正确率的大模型。）_百度百科](https://baike.baidu.com/item/%E6%8E%A8%E7%90%86%E6%A8%A1%E5%9E%8B/68827314)  

又称 `思考模型` 、 `大型推理模型` ，是一类经过微调的大语言模型（LLM）  
通过生成中间步骤（推理轨迹）实现多步问题求解，并在输出最终回答前对结果进行迭代优化，在数学、编程及依赖逻辑推理的领域表现突出  
该类模型学会了思维链、自我反省和智能分配算力三项能力  

> Tips:（以下是一些代表性模型）  
> 1.`OpenAI` 于2024年9月发布的 `ChatGPT-o1` 模型  
> 2.`深度求索` 于2025年1月发布的 `Deepseek-R1` 模型  



#### ReAct
>参见 [ReAct（一种语言智能体开发方法）_百度百科](https://baike.baidu.com/item/ReAct/69761279)  

是一种语言智能体开发方法，将思维链推理与外部工具使用相结合，通过“想→做→看”循环与环境交互  



#### Agent Loop（智能体循环）
> 参见 [Agent循环_百度百科](https://baike.baidu.com/item/Agent%E5%BE%AA%E7%8E%AF/68685735)  

是AI智能体通过循环机制执行多步骤任务的技术，核心为 `感知-推理-行动` 循环  



#### MCP（模型上下文协议）
> 参见 [MCP (Model Context Protocol)，一篇就够了。](https://zhuanlan.zhihu.com/p/29001189476)  

英文全称：`Model Context Protocol`  
由 `Anthropic` 于 `2024年底` 发布，定义了应用程序和 AI 模型之间交换上下文信息的方式

#### RAG（检索增强生成）
> 参见 [检索增强生成_百度百科](https://baike.baidu.com/item/%E6%A3%80%E7%B4%A2%E5%A2%9E%E5%BC%BA%E7%94%9F%E6%88%90/64380539)  

英文全称：`Retrieval-augmented Generation`  
是一种结合检索和生成技术的模型，它通过引用外部知识库的信息来生成答案或内容，具有较强的可解释性和定制能力，适用于问答系统、文档生成、智能助手等多个自然语言处理任务中  



#### Memory（记忆）



#### Skills（技能）
> 参见 [Skills（一种标准扩展规范）_百度百科](https://baike.baidu.com/item/Skills/67463660)  

由 `Anthropic` 于 `2025年10月` 推出，是一种标准扩展规范，是可以让Agent变得可靠、可控、可复用的技能包  



#### Harness Engineering（驾驭工程）
> 参见 [驾驭工程_百度百科](https://baike.baidu.com/item/%E9%A9%BE%E9%A9%AD%E5%B7%A5%E7%A8%8B/67627768)  

旨在通过构建系统环境来提升大模型的使用效果，而非单纯追求模型性能  

##### Context Engineering（上下文工程）
> 参见 [上下文工程_百度百科](https://baike.baidu.com/item/%E4%B8%8A%E4%B8%8B%E6%96%87%E5%B7%A5%E7%A8%8B/67621569)  

##### HITL（人在回路）
> 参见 [人在回路_百度百科](https://baike.baidu.com/item/%E4%BA%BA%E5%9C%A8%E5%9B%9E%E8%B7%AF/18886007)  

英文全称：`Human-in-the-loop`  
又称 `人机闭环系统` 、 `人机互助系统` ，指人存在于算法回路中，与算法共同参与单个特定决策  

##### Plan Mode（计划模式）
> 参见 [Plan Mode_百度百科](https://baike.baidu.com/item/Plan%20Mode/67435822)  

是一种AI辅助编程模式或工作范式，允许开发者在专用工作空间中与AI助手协作，进行结构化头脑风暴、任务规划和架构讨论，而不会对代码库或数据做出实际修改  

##### SubAgent（子智能体）
> 参见 [SubAgent（AI多智能体系统中的子代理模式）_百度百科](https://baike.baidu.com/item/SubAgent/67904373)  

又称 `子代理` ，是AI多智能体系统中的一种专家代理模式，由主代理或用户按需显式调用以处理特定任务  



#### Agent Team（智能体团队）

> Claude Code于2026年2月推出Agent Teams功能的研究预览版  



#### Loop Engineering（循环工程）
> 参见 [循环工程_百度百科](https://baike.baidu.com/item/%E5%BE%AA%E7%8E%AF%E5%B7%A5%E7%A8%8B/68064696)  

开发者不再需要逐句向编程智能体（coding agent）发送提示词（Prompt），而是转变为“智能体系统设计师”，通过设计一套包含自动发现、任务分派、执行、验证和迭代的闭环系统，让循环机制去自主驱动和提示Agent  



#### Coding-agent（编程智能体）
> 参见 [coding-agent_百度百科](https://baike.baidu.com/item/coding-agent/67581685)  

又称 `编码智能体` ，是基于大型语言模型（LLM）的AI编程助手，专为辅助软件开发，可自动生成、补全、调试及优化代码  



#### OpenClaw
> 参见[OpenClaw_百度百科](https://baike.baidu.com/item/OpenClaw/67313290)  

- 官网：https://openclaw.ai  
- Github：https://github.com/openclaw/openclaw  

非官方的中文昵称：`龙虾`  
是奥地利软件工程师 `彼得·斯坦伯格` 开发的开源AI智能体，于 `2025年11月` 推出  


##### Gateway（网关）


##### Heartbeat（心跳）



#### Hermes
> 参见 [Hermes Agent_百度百科](https://baike.baidu.com/item/Hermes%20Agent/67487182)  

- 官网：https://hermesagent.com/  
- Github：https://github.com/nousresearch/hermes-agent  

昵称 `爱马仕` ，是 `Nous Research` 于 `2026年2月` 推出的开源自主AI智能体框架，主打自我进化与跨会话记忆  



#### Person-agent（个人智能体）
包含 `Agent Loop` 、 `长期记忆` 、 `定时任务` 、 `云电脑` 等  



#### Super-agent（超级智能体）
> 参见 [Super-agent架构_百度百科](https://baike.baidu.com/item/Super-agent%E6%9E%B6%E6%9E%84/69580175?fromtitle=%E8%B6%85%E7%BA%A7%E6%99%BA%E8%83%BD%E4%BD%93&fromid=69592555)  

由 `DeepSeek Harness团队` 于 `2026年10月` 提出  
该架构由 `双层架构（Router与Worker）` 、 `事件驱动` 、 `面向人的交互` 、 `计算与状态及环境分离` 、 `Watchdog（看门狗）` 五部分组成，具备连续、高效、主动和持久四项基础特征  

> Tips：
> 1.`Router`：负责承接人类交互、维护全局上下文并分派任务  
> 2.`Worker`：在相互隔离的会话中并发执行具体工作，不直接向用户回复，而是将状态和结果汇报给Router  
> 3.`事件驱动机制`：群聊消息、邮件与日程提醒、代码审查评论、CI运行结果等外部信息被称为Trigger，系统先通过程序规则过滤事件，再交由大模型判断是否需要采取行动  
> 4.`面向人的交互`：文章提出异步ReAct Loop，将耗时工具调用改为异步的start()和stop()，Agent启动后台任务后即可返回Started状态，后台结果随后作为新事件进入会话  
> 5.`计算与状态及环境分离`：将Agent Loop的计算、会话状态和执行环境进行解耦，计算与持久化状态放在云端，执行环境则可以保留在用户本地设备  
> 6.系统在主架构之外设置独立的 `Watchdog Session`：形成外部控制回路，监控接口报错、状态恢复失败等基础设施问题，并通过模型判断Worker是否取得实质进展、执行方向是否偏离目标，在发现异常时介入修复  




### Context（上下文）

#### Context Rot（上下文腐烂）
> 参见 [上下文腐烂_百度百科](https://baike.baidu.com/item/%E4%B8%8A%E4%B8%8B%E6%96%87%E8%85%90%E7%83%82/67362395)  

又称 `上下文衰减` 、 `中间信息丢失`  
指大型语言模型在处理超长上下文时，其性能随输入长度增加而下降的现象  






## 参考链接
- [这 3 年 AI 是怎么进化的？一口气看完！_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1NCk1zfEYx)  






## 后记
怎么感觉内容好多，要搞不过来了Orz

