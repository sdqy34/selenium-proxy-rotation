# Selenium Proxy Python 完整实战指南：如何在 Selenium 中配置代理？如何处理需要认证的代理？如何用 Python 实现自动 IP 轮换？（附 Webshare 代理接入教程与代码模板）

凌晨两点，爬虫又挂了。

第 47 次被目标网站封 IP 的时候，我盯着屏幕上那个熟悉的 `403 Forbidden`，终于决定不再硬刚。Selenium 配代理这件事，听起来五分钟能搞定，真上手才发现坑比想象中多得多——有的代理需要用户名密码，Selenium 原生不支持；有的代理换了 IP 但浏览器指纹暴露；还有的明配置好了，跑起来却显示本地 IP。

如果你也在折腾 selenium proxy python 这套组合，这篇文章会把所有踩过的坑掰开揉碎讲清楚。从最基础的 HTTP 代理配置，到 SOCKS5、用户名密码认证、自动轮换 IP、selenium-wire 高级用法，再到怎么挑一家靠谱的代理服务商，每个环节都给可以直接复制的代码。

## 什么是 Selenium Proxy Python？一句话解释

Selenium Proxy Python 指的是在 Python 中通过 Selenium WebDriver 操控浏览器时，让所有网络请求经过代理服务器转发的一整套技术方案。简单说，就是让你的爬虫"换个身份"去访问目标网站，避开 IP 封禁、地域限制和反爬检测。

为什么要这样做？目标网站看到的 IP 不再是你的真实 IP，而是代理服务器的 IP。换不同的代理就等于换不同的访问者身份，封一个换一个，业务持续跑下去。

## 为什么 Selenium 配代理这么麻烦？先讲清楚底层逻辑

Selenium 不是网络库。它是浏览器自动化工具——背后真正发请求的是 Chrome、Firefox 或 Edge 这些浏览器本身。你想让请求走代理，本质是让浏览器去走代理。

这就带来三个常见痛点：

第一，浏览器对认证代理不友好。HTTP/HTTPS 代理如果需要用户名密码，Chrome 默认会弹一个登录框等你手动输入。爬虫脚本看到弹框就傻了。

第二，每次启动浏览器的开销很大。你不可能每发一个请求就重启一次 Chrome，所以"每请求换 IP"在 Selenium 里实现起来比 requests 库复杂得多。

第三，浏览器指纹比 IP 还重要。换了 IP 但User-Agent、屏幕分辨率、Canvas 指纹都一样，反爬系统照样能识别。代理只解决一半问题。

理解这三点，后面的方案设计就有方向了。

## 主流代理类型对比：HTTP、HTTPS、SOCKS5、住宅代理、数据中心代理

挑代理之前先搞懂类型差异，不然花了钱效果还不好。

| 代理类型 | 速度 | 稳定性 | 反检测能力 | 适用场景 |
| --- | --- | --- | --- | --- |
| 数据中心代理（HTTP/HTTPS） | 极快 | 高 | 一般 | 普通爬虫、SEO 监控、批量请求 |
| 住宅代理 | 中等 | 中高 | 强 | 电商抓取、社交平台、广告验证 |
| 移动代理（4G/5G） | 中等 | 中 | 极强 | 严格反爬场景、AP 数据抓取 |
| SOCKS5 代理 | 快 | 高 | 中 | 需要 TCP/UDP 全协议转发的场景 |
| 静态住宅代理 | 较快 | 极高 | 强 | 账号管理、长时间会话保持 |

数据中心代理便宜、速度快，但 IP 段容易被识别为机房 IP，很多反爬系统直接拉黑。住宅代理是真实家庭宽带 IP，反检测能力强但价格更高。这两类是 selenium proxy python 项目里用得最多的。

## 上手最快的方案：用 Webshare 跑通 Selenium 代理

讲完理论该写代码了。我自己常用的代理服务是 Webshare，主要因为它有免费套餐能让你完整测试代码再决定要不要付费——免费就给 10 个代理 IP 和每月 1GB 流量，足够调试用。

[👉 查看 Webshare 全部套餐与折扣](https://bit.ly/web_share)

注册完进控制台，在 "Proxy" → "Proxy List" 页面能看到你的代理列表，每行长这样：


198.239.134:6540:username:password
207.244.217.165:6712:username:password


格式是 `IP:端口:用户名:密码`。注意 Webshare 默认用的是 HTTP 代理，所有套餐都自带用户名密码认证。

### 方案一：最基础的 HTTP 代理（不带认证）

如果你的代理不需要用户名密码（比如自建代理或者部分免费代理），代码非常简单：

python
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

PROXY = "198.23.239.134:6540"

chrome_options = Options()
chrome_options.add_argument(f'--proxy-server=http://{PROXY}')

driver = webdriver.Chrome(options=chrome_options)
driver.get("https://httpbin.org/ip")
print(driver.page_source)
driver.quit()


跑完打开看到的 IP 应该是代理的 IP，不是你本机的。如果还是本机 IP，多半是代理没生效或者格式写错了。

### 方案二：带用户名密码认证的 HTTP 代理（最常见情况）

绝大部分商业代理服务都要求认证。Selenium 处理认证代理有三条路：扩展插件法、selenium-wire 法、Chrome CDP 法。我推荐 selenium-wire，因为最灵活。

先装库：

bash
pip install selenium-wire blinker==1.7.0


`blinker` 版本要锁住，selenium-wire 在新版本 blinker 上有兼容问题，这是踩过的坑。

完整代码：

python
from seleniumwire import webdriver

PROXY_HOST = "p.webshare.io"
PROXY_PORT = 80
PROXY_USER = "your_username"
PROXY_PASS = "your_password"

seleniumwire_options = {
    'proxy': {
        'http': f'http://{PROXY_USER}:{PROXY_PASS}@{PROXY_HOST}:{PROXY_PORT}',
        'https': f'http://{PROXY_USER}:{PROXY_PASS}@{PROXY_HOST}:{PROXY_PORT}',
        'no_proxy': 'localhost,127.0.1'
    }
}

driver = webdriver.Chrome(seleniumwire_options=seleniumwire_options)
driver.get("https://httpbin.org/ip")
print(driver.page_source)
driver.quit()


Webshare 提供了一个统一的入口 `p.webshare.io:80`，每次请求会自动从你的 IP 池里挑一个出去。这种"后端轮换"模式非常省心，不用自己写轮换逻辑。

### 方案三：原生 Selenium + 浏览器扩展处理认证

不想引入 selenium-wire 的话，可以动态生成一个 Chrome 扩展来处理认证弹框。代码长一点但纯原生：

python
import os
import zipfile
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

def create_proxy_extension(host, port, user, password):
    manifest_json = """
    {
        "version": "1.0.0",
        "manifest_version": 2,
        "name": "Proxy Auth",
        "permissions": [
            "proxy", "tabs", "unlimitedStorage", "storage",
            "<all_urls>", "webRequest", "webRequestBlocking"
        ],
        "background": {"scripts": ["background.js"]}
    }
    """

    background_js = f"""
    var config = {{
        mode: "fixed_servers",
        rules: {
            singleProxy: {{
                scheme: "http",
                host: "{host}",
                port: parseInt({port})
            }},
            bypassList: ["localhost"]
        }}
    }};
    chrome.proxy.settings.set({{value: config, scope: "regular"}}, function() {{});
    function callbackFn(details) {{
        return {{authCredentials: {username: "{user}", password: "{password}"}}};
    }}
    chrome.webRequest.onAuthRequired.addListener(
        callbackFn,
        {urls: ["<all_urls>"]}},
        ['blocking']
    );
    """

    pluginfile = 'proxy_auth.zip'
    with zipfile.ZipFile(pluginfile, 'w') as zp:
        zp.writestr("manifest.json", manifest_json)
        zp.writestr("background.js", background_js)
    return pluginfile

ext = create_proxy_extension("p.webshare.io", 80, "your_username", "your_password")
options = Options()
options.add_extension(ext)

driver = webdriver.Chrome(options=options)
driver.get("https://httpbin.org/ip")
print(driver.page_source)
driver.quit()
os.remove(ext)


这套代码我从 2019 年就一直在用，到现在 Chrome 130+ 版本依然能跑。注意 `headless` 模式下扩展可能不生效，需要用 `--headless=new`。

## IP 轮换的两种思路：服务端轮换 vs 客户端轮换

selenium proxy python 项目里 IP 轮换有两种实现路径，搞清楚再选方案。

**服务端轮换**：你只连一个固定入口（比如 `p.webshare.io:80`），代理服务商在后端自动给你换 IP。优点是代码超简单，每次请求换一个 IP 自动完成。缺点是你控制不了换的频率和粒度。

**客户端轮换**：你拿到一组代理 IP 列表，每次启动浏览器或每发一定数量请求时，自己从列表里挑一个用。优点是完全可控，可以根据响应状态码、封禁情况智能切换。缺点是要写更多代码。

如果你做的是大规模数据采集，建议两种结合用。下面是客户端轮换的实现：

python
import random
from seleniumwire import webdriver

PROXY_LIST = [
    "198.23.239.134:6540:user1:pass1",
    "207.244.217.165:6712:user2:pass2",
    "107.172.163.27:6543:user3:pass3",
    # ... Webshare 控制台直接复制粘贴
]

def get_driver_with_random_proxy():
    proxy_str = random.choice(PROXY_LIST)
    host, port, user, pwd = proxy_str.split(':')
    sw_options = {
        'proxy': {
            'http': f'http://{user}:{pwd}@{host}:{port}',
            'https': f'http://{user}:{pwd}@{host}:{port}',
            'no_proxy': 'localhost,127.0.0.1'
        }
    }
    return webdriver.Chrome(seleniumwire_options=sw_options)

# 每次调用拿到一个用不同代理的 driver
for i in range(5):
    driver = get_driver_with_random_proxy()
    driver.get("https://httpbin.org/ip")
    print(f"Request {i+1}:", driver.find_element("tag name", "body").text)
    driver.quit()


实际生产里我会再加一层：每次请求成功后把当前 IP 标记为"健康"，遇到 403 或 429 就把这个 IP 暂时拉黑 30 分钟，下次轮换跳过它。

## SOCKS5 代理在 Selenium 里怎么配？

如果你的代理是 SOCKS5 协议（部分场景下比 HTTP 快），配置参数不一样：

python
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

options = Options()
options.add_argument('--proxy-server=socks5://198.23.239.134:1080')

driver = webdriver.Chrome(options=options)
driver.get("https://httpbin.org/ip")


Chrome 原生支持 SOCKS5，但 SOCKS5 认证在浏览器层面同样麻烦。selenium-wire 也支持：

python
sw_options = {
    'proxy': {
        'http': 'socks5://user:pass@host:port',
        'https': 'socks5://user:pass@host:port',
    }
}


注意 Webshare 的标准套餐是 HTTP 代理，SOCKS5 需要单独购买或选支持 SOCKS5 的套餐。

[👉 立即查看 Webshare 套餐与价格](https://bit.ly/web_share)

## Webshare 全部套餐对比（含按需配置 / Pay As You Go）

下面这张表整理了 Webshare 目前对外销售的代理产品类型，每条都给出了对应的购买入口。具体单价在你勾选并发数、IP 数量、流量包之后实时生成，下表中的"起步价"是当前页面默认配置下的最低门槛。

| 套餐类型 | 适用场景 | 起步价 | 计费方式 | 购买入口 |
| --- | --- | --- | --- | --- |
| Free | 试用、本地调试 | $0 | 永久免费，10 个代理 IP / 1GB 流量 | [ 立即免费注册](https://bit.ly/web_share) |
| Static Proxy（数据中心） | 大批量爬虫、SEO 监控 | 按 IP 数量阶梯定价，最低 100 IP 起 | 月付，按 IP 数量 + 月流量配额 | [ 选购数据中心代理](https://bit.ly/web_share) |
| Rotating Residential | 严格反爬、电商抓取 | 按流量包定价，从小到大梯度可选 | 按GB 计费，IP 数量不受限 | [ 选购住宅代理](https://bit.ly/web_share) |
| Static Residential ISP | 账号管理、长会话保持 | 按 IP 数量定价，自带固定家宽 IP | 月付，IP 长期不变 | [ 选购静态住宅代理](https://bit.ly/web_share) |
| Pay As You Go（按需付费） | 流量需求不稳定 | 无月费 | 用多少付多少 | [ 开通按需付费](https://bit.ly/web_share) |
| Custom / Enterprise | 大企业定制 | 联系销售 | 定制合同 | [ 咨询企业方案](https://bit.ly/web_share) |

我自己跑中小型 selenium proxy python 项目用 Static Proxy 100 IP 包就够了，性价比相当高。需要做严肃的电商或社交平台抓取就上 Rotating Residential，反检测效果差距很明显。所有付费套餐都有 30 天退款保障，先买先测。

## 怎么验证代理真的生效了？三个必查点

代码跑起来不报错不代表代理就生效了。亲自验证才能放心。

**第一查 IP 是否真的换了**。访问 `https://httpbin.org/ip` 或 `https://ipinfo.io/json`，看返回的 IP 是不是代理的 IP。如果是你的本机 IP，代理压根没生效。

**第二查 WebRTC 是否泄漏**。WebRTC 协议会绕过代理直接暴露你的真实 IP。打开 `https://browserleaks.com/webrtc` 检查。如果泄漏了，需要在 Chrome 启动参数里禁用 WebRTC：

python
options.add_argument('--disable-webrtc')
options.add_experimental_option("prefs", {
    "webrtc.ip_handling_policy": "disable_non_proxied_udp",
    "webrtc.multiple_routes_enabled": False,
    "webrtc.nonproxied_udp_enabled": False
})


**第三查 DNS 是否走代理**。有些配置下 IP 走代理但 DNS 解析还是走本地，这同样会暴露身份。selenium-wire 默认会让 DNS 也走代理，如果用原生 Selenium 配 SOCKS5 想强制 DNS 走代理，加 `--proxy-server=socks5h://`（注意是 socks5h 不是 socks5）。

## 反爬升级：代理之外还要做哪些防护？

光换 IP 不够。现代反爬系统会综合检测浏览器指纹、行为模式、TLS 握手特征。selenium proxy python 想真正"隐身"，至少还要做这几件事：

**用 undetected-chromedriver 替代普通 chromedriver**。它修补了一堆 Selenium 留下的特征痕迹（比如 `navigator.webdriver` 属性）。装法：

bash
pip install undetected-chromedriver


跟 selenium-wire 配合用：

python
import seleniumwire.undetected_chromedriver as uc

options = uc.ChromeOptions()
sw_options = {
    'proxy': {
        'http': 'http://user:pass@p.webshare.io:80',
        'https': 'http://user:pass@p.webshare.io:80',
    }
}
driver = uc.Chrome(options=options, seleniumwire_options=sw_options)


**随机化 User-Agent 和窗口大小**。同一个 IP 反复用同样的 UA 等于自我标记。

**模拟人类操作节奏**。鼠标移动用贝塞尔曲线，点击之间加 0.5-3 秒随机停顿，滚动用平滑滚动而不是瞬间跳转。

**保持 cookie 一致性**。如果你的策略是同一账号长期用同一个 IP，那就用 Webshare 的静态住宅代理，配合 cookie 持久化。

## 完整生产级代码模板（直接拿走用）

把上面所有要点合并，下面这套是我生产环境实际在跑的模板，做了基础的健壮性处理：

python
import random
import time
from seleniumwire import webdriver
from selenium.webdriver.chrome.options import Options
from selenium.common.exceptions import WebDriverException

PROXY_POL = [
    ("p.webshare.io", 80, "your_user", "your_pass"),
]

USER_AGENTS = [
    "Mozila/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130.0.0 Safari/537.36",
    "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130.0.0.0 Safari/537.36",
]

def build_driver():
    host, port, user, pwd = random.choice(PROXY_POOL)
    chrome_options = Options()
    chrome_options.add_argument(f'--user-agent={random.choice(USER_AGENTS)}')
    chrome_options.add_argument('--disable-blink-features=AutomationControlled')
    chrome_options.add_argument('--disable-webrtc')
    chrome_options.add_experimental_option("excludeSwitches", ["enable-automation"])
    chrome_options.add_experimental_option('useAutomationExtension', False)
    sw_options = {
        'proxy': {
            'http': f'http://{user}:{pwd}@{host}:{port}',
            'https': f'http://{user}:{pwd}@{host}:{port}',
            'no_proxy': 'localhost,127.0.1'
        },
        'verify_ssl': False,
    }
    
    driver = webdriver.Chrome(options=chrome_options, seleniumwire_options=sw_options)
    driver.execute_cdp_cmd("Page.addScriptToEvaluateOnNewDocument", {
        "source": "Object.defineProperty(navigator, 'webdriver', {get: () => undefined})"
    })
    return driver

def fetch_with_retry(url, max_retries=3):
    for attempt in range(max_retries):
        driver = None
        try:
            driver = build_driver()
            driver.set_page_load_timeout(30)
            driver.get(url)
            time.sleep(random.uniform(2, 5))
            return driver.page_source
        except WebDriverException as e:
            print(f"Attempt {attempt+1} failed: {e}")
            time.sleep(random.uniform(3, 8))
        finally:
            if driver:
                driver.quit()
    return None

if __name__ == "__main__":
    html = fetch_with_retry("https://httpbin.org/ip")
    print(html)


跑通之后根据自己的目标网站调整等待时间、UA 池规模、重试逻辑。

## Webshare 的优势（基于实测体验）

用过四五家代理服务商之后，Webshare 留下来主要是这几点：

控制台清爽，新建账号直接给你 10 个免费 IP，不用先充值才能测试。绝大部分服务商都是先充值才给一两个测试 IP，体验差很多。

支持按 IP 替换。买了 100 个 IP，发现某些 IP 被目标网站封了，可以在控制台一键换一批新 IP，不用重新购买。

文档里直接给了 selenium-wire、puppeteer、scrapy 的接入示例，新手照抄就能跑通。

价格透明。配置面板里勾选 IP 数量、并发线程数、月流量配额，价格实时计算，没有隐藏费用。30 天退款政策也是真的退——我测试过。

[👉 立即领取 Webshare 免费代理](https://bit.ly/web_share)

## 常见问题 FAQ

**Q1: Selenium 配代理后访问 HTTPS 网站报证书错误怎么办？**

selenium-wire 拦截 HTTPS 请求时会注入自己的根证书。如果出现 `NET::ERR_CERT_AUTHORITY_INVALID`，在 Chrome options 里加 `--ignore-certificate-errors`，或者在 selenium-wire options 里设置 `verify_ssl: False`。生产环境建议把 selenium-wire 的根证书添加到系统信任列表。

**Q2: 为什么我配了代理但访问目标网站还是被封？**

三种可能。一是代理类型不对——数据中心 IP 在严格反爬网站上很容易被识别，换住宅代理试。二是浏览器指纹暴露，用 undetected-chromedriver 重新跑。三是行为模式太机械，请求间隔加随机化，鼠标轨迹模拟人类。

**Q3: Webshare 的免费版能用来跑生产爬虫吗？**

不建议。免费版每月 1GB 流量，10 个 IP，并发线程数有限制，更适合开发调试。如果只是低频小规模采集（比如每天几百次请求）勉强够用，但任何严肃项目都应该上付费套餐。

**Q4: selenium proxy python 和 requests 库配代理有什么区别？**

requests 库是纯 HTTP 客户端，配代理就一行 `proxies={'http': '...', 'https': '...'}` 搞定。Selenium 操控的是真实浏览器，请求会执行 JavaScript、加载图片、走完整渲染流程。所以 Selenium 适合抓 JS 渲染的页面或需要模拟用户操作的场景，requests 适合纯接口或静态 HTML 抓取。两者性能差好几个数量级。

**Q5: 一个 IP 用多久应该轮换？**

看目标网站的反爬强度。普通网站一个 IP 用 50-100 个请求没问题；电商类（Amazon、淘宝级别）建议每 5-10 个请求换一次；社交平台（Instagram、LinkedIn）甚至建议一个 IP 配一个账号长期绑定，强行轮换反而触发风控。

**Q6: headless 模式下代理会失效吗？**

新版 Chrome 的 `--headless=new` 模式下扩展和代理都正常工作。老的 `--headless` 模式下扩展加载有问题，建议都切到 `--headless=new`。selenium-wire 在 headless 模式下完全没有这个问题。

## 一句话总结

selenium proxy python 这套技术的核心就三件事：选对代理类型、处理好认证、做好反检测。代理服务商先用 Webshare 免费版跑通流程，确认你的代码逻辑没问题之后再决定要不要升级付费套餐——这是最省钱的路径。

[👉 从 Webshare 免费套餐开始测试](https://bit.ly/web_share)

爬虫不是写完代码就一劳永逸的事，目标网站的反爬策略会迭代，你的代理策略和浏览器指纹方案也要跟着升级。把这篇文章收藏起来，遇到具体问题回来对应章节查代码模板，比每次都重新搜索效率高得多。
