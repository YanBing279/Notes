---
title: Python爬虫入门指南
date: 2026-01-03 09:00:00
tags:
  - Python
  - 爬虫
categories:
  - 技术杂文
  - 爬虫历史系列
index_img: /img/default.png
excerpt: 网络爬虫是什么？怎么用Python写一个简单的爬虫？这篇文章带你入门。
---

# Python爬虫入门指南

网络爬虫（Web Crawler）是一种自动获取网页内容的程序。本文将介绍如何使用 Python 编写一个简单的网络爬虫。

## 什么是爬虫？

爬虫，也叫网络蜘蛛（Spider），是一种按照一定规则自动抓取互联网信息的程序。搜索引擎就是最大的爬虫应用。

## 基础知识

在开始写爬虫之前，你需要了解：

1. **HTTP 协议** - 了解请求和响应的基本概念
2. **HTML 结构** - 知道如何从网页中提取数据
3. **Python 基础** - 熟悉 Python 语法

## 常用库

### requests - 发送HTTP请求

```python
import requests

# 发送 GET 请求
response = requests.get('https://example.com')
print(response.status_code)  # 状态码
print(response.text)         # 响应内容

# 发送带参数的请求
params = {'key': 'value'}
response = requests.get('https://example.com', params=params)

# 发送 POST 请求
data = {'username': 'user', 'password': 'pass'}
response = requests.post('https://example.com/login', data=data)
```

### BeautifulSoup - 解析HTML

```python
from bs4 import BeautifulSoup

html = '''
<html>
<head><title>示例页面</title></head>
<body>
    <div class="content">
        <h1>标题</h1>
        <p>这是一段文字</p>
        <a href="https://example.com">链接</a>
    </div>
</body>
</html>
'''

soup = BeautifulSoup(html, 'html.parser')

# 获取标题
title = soup.find('h1').text
print(title)  # 输出: 标题

# 获取所有链接
links = soup.find_all('a')
for link in links:
    print(link.get('href'))

# CSS 选择器
content = soup.select('.content p')
```

## 完整示例

下面是一个爬取网页标题的完整示例：

```python
import requests
from bs4 import BeautifulSoup

def crawl_title(url):
    """爬取网页标题"""
    try:
        # 设置请求头，模拟浏览器
        headers = {
            'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
        }
        
        # 发送请求
        response = requests.get(url, headers=headers, timeout=10)
        response.raise_for_status()
        
        # 解析HTML
        soup = BeautifulSoup(response.text, 'html.parser')
        
        # 获取标题
        title = soup.find('title')
        return title.text if title else '无标题'
        
    except Exception as e:
        return f'爬取失败: {e}'

# 使用示例
if __name__ == '__main__':
    url = 'https://www.python.org'
    title = crawl_title(url)
    print(f'网页标题: {title}')
```

## 注意事项

1. **遵守 robots.txt** - 尊重网站的爬虫协议
2. **控制请求频率** - 不要给服务器造成过大压力
3. **设置合理的 User-Agent** - 模拟正常浏览器行为
4. **处理异常** - 网络请求可能失败，要做好异常处理
5. **遵守法律法规** - 不要爬取敏感或非法内容

## 进阶方向

- **Scrapy** - 强大的爬虫框架
- **Selenium** - 处理动态页面
- **异步爬虫** - 提高爬取效率
- **分布式爬虫** - 大规模数据采集

## 总结

Python 爬虫入门并不难，掌握 requests 和 BeautifulSoup 就可以完成大部分简单的爬取任务。但要成为爬虫高手，还需要不断学习和实践。

