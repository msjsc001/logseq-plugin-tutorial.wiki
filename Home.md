# 🌲Logseq 自然语言插件编写指南 / Logseq Natural Language Plugin Writing Guide
- 这是一个为 Logseq 用户设计的自然语言插件编写教程，帮助你掌握自然语言编程的方法，只要你会打字和基本的操作电脑跟着文章走，快的1小时内就能编写出插件并发布到插件市场，如果你母语不是中文请用浏览器翻译插件查看一样能学会。
- This is a tutorial designed for Logseq users to help you learn natural language programming methods. If you know how to type, have basic computer skills, and follow this guide, you can write a plugin and publish it to the marketplace in as little as an hour. If your native language isn't Chinese, please use a browser translation plugin to view this guide – you'll still be able to learn.
- 除开前言，可以把各步骤内容直接复制给 AI 叫 AI 提示着你直接弄即可，无须逐字学习！
- Apart from the preface, you can directly copy the content of each step and give it to an AI, asking it to guide you through the process directly. There's no need to study it word by word!
---
## 🚩前言
- 1、[请先看前言](https://github.com/msjsc001/logseq-plugin-tutorial/wiki/%E8%AF%B7%E5%85%88%E7%9C%8B%E5%89%8D%E8%A8%80)
---
## 🚩基本准备
- 1、[安装VScode](https://github.com/msjsc001/logseq-plugin-tutorial/wiki/%E5%AE%89%E8%A3%85VScode)
- 2、[准备开发环境](https://github.com/msjsc001/logseq-plugin-tutorial/wiki/%E5%87%86%E5%A4%87%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83)
- 3、[安装Cursor](https://github.com/msjsc001/logseq-plugin-tutorial/wiki/%E5%AE%89%E8%A3%85Cursor) 
	- 对于第3、步和第4、步，目前我更推荐使用`VScode编辑器+RooCode插件+Gemini 2.5 Pro模型`这里就不具体写更新如何使用了网上很多教程。这里的`安装Cursor`、`使用Cursor写logseq插件`依然是个好的参考，但编程效果就目前而言最好性价比的是`VScode编辑器+RooCode插件+Gemini 2.5 Pro模型`。之前 `Cursor` 是最好的几乎市面上的主流工具和模型我都有测试过，如果你在用`Cursor`我更推荐使用`Gemini 2.5 Pro`配合-20250401

---
## 🚩插件编写、使用、同步到官方
- 4、[使用Cursor写logseq插件](https://github.com/msjsc001/logseq-plugin-tutorial/wiki/%E4%BD%BF%E7%94%A8Cursor%E5%86%99logseq%E6%8F%92%E4%BB%B6)
- 5、[编写好logseq插件后的使用](https://github.com/msjsc001/logseq-plugin-tutorial/wiki/%E7%BC%96%E5%86%99%E5%A5%BDlogseq%E6%8F%92%E4%BB%B6%E5%90%8E%E7%9A%84%E4%BD%BF%E7%94%A8)
- 6、[如何把插件同步到官方社区](https://github.com/msjsc001/logseq-plugin-tutorial/wiki/%E5%A6%82%E4%BD%95%E6%8A%8A%E6%8F%92%E4%BB%B6%E5%90%8C%E6%AD%A5%E5%88%B0%E5%AE%98%E6%96%B9%E7%A4%BE%E5%8C%BA)
---
## 🚩心得分享
- 7、[想写的好写的快的心得分享](https://github.com/msjsc001/logseq-plugin-tutorial/wiki/%E6%83%B3%E5%86%99%E7%9A%84%E5%A5%BD%E5%86%99%E7%9A%84%E5%BF%AB%E7%9A%84%E5%BF%83%E5%BE%97%E5%88%86%E4%BA%AB)
---
## 🚩其它资源(给AI看的资料)
- [logseq-api文档.zip](https://github.com/msjsc001/logseq-plugin-tutorial/blob/main/logseq-api%E6%96%87%E6%A1%A3.zip)
- [下边资料需结合开发模板　logseq-word-count-plugin　使用](https://github.com/msjsc001/logseq-word-count-plugin)
- [推送插件市场步骤](https://github.com/msjsc001/logseq-word-count-plugin/blob/main/%E6%8E%A8%E9%80%81%E6%8F%92%E4%BB%B6%E5%B8%82%E5%9C%BA%E6%AD%A5%E9%AA%A4.md)
- [打包流程](https://github.com/msjsc001/logseq-word-count-plugin/blob/main/%E6%89%93%E5%8C%85%E6%B5%81%E7%A8%8B.md)
---
# 🥫本教程能达到的效果
- 下图是我通过自然语言写的第一个logseq插件功能是“页面文字统计”，**从写到发布到社区中途没有编辑过1次代码**！
- ![image](https://github.com/user-attachments/assets/430f1707-83d8-4334-bd2f-d5d6dff7e24a)
- 你可以把本项目作为你第一个开发的模板提交给AI叫AI在此基础上开发，它是一个完整可编辑的项目：[项目地址　logseq-word-count-plugin](https://github.com/msjsc001/logseq-word-count-plugin)