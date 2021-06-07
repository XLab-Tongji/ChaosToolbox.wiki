k6 是一个以开发人员为中心的免费开源负载测试工具，旨在使性能测试成为一种高效且愉快的体验。

### 1.安装k6

**macOS**

使用 [Homebrew](https://brew.sh/):

```bash
$ brew install k6
```

**Windows**

如果你使用[Chocolatey 包管理器，你可以安装非官方的 k6 包：

```plain
choco install k6
```

否则可以手动下载安装[最新的官方.msi包](https://dl.k6.io/msi/k6-latest-amd64.msi)。

### 2.运行K6

从运行一个简单的本地脚本开始。复制下面的代码，将其粘贴到编辑器中，并将其另存为“script.js”：

```javascript
import http from 'k6/http';
import { sleep } from 'k6';

export default function () {
  http.get('http://test.k6.io');
  sleep(1);
}
```

然后运行k6：

```bash
$ k6 run script.js
```

### 3.demo

脚本的全局选项

阶段-渐变模式

阈值-测试的通过/失败标准

ext-负载影响云服务测试名称和分布使用的选项

```js
export let options = {
    stages: [
        { target: 200, duration: "1m" },
        { target: 200, duration: "3m" },
        { target: 0, duration: "1m" }
    ],
    thresholds: {
        "http_req_duration": ["p(95)<500"],
        "http_req_duration{staticAsset:yes}": ["p(95)<100"],
        "check_failure_rate": ["rate<0.3"]
    },
    ext: {
        loadimpact: {
          // projectID: 3113635,
            name: "Insights Demo with Cloud Execution",
            distribution: {
                scenarioLabel1: { loadZone: "amazon:us:ashburn", percent: 50 },
                scenarioLabel2: { loadZone: "amazon:ie:dublin", percent: 50 }
            }
        }
    }
};
```

自定义指标，在主函数之前实例化它们

```js
let successfulLogins = new Counter("successful_logins");
let checkFailureRate = new Rate("check_failure_rate");
let timeToFirstByte = new Trend("time_to_first_byte", true);
```

主要功能：在测试执行期间虚拟用户将循环的内容。

我们定义第一组。页面在本质上符合一个组的概念。

此逻辑只会对太多URL强制执行性能警报，可使用env URL\u alert强制执行，同时，此逻辑强调了以编程方式在脚本中正确执行操作的能力。

```js
export default function() {
    group("Front page", function() {
        let res = null;
        if (__ENV.URL_ALERT) {
            res = http.get("http://test.k6.io/?ts=" + Math.round(randomIntBetween(1,2000)));
        } else {
            res = http.get("http://test.k6.io/?ts=" + Math.round(randomIntBetween(1,2000)), { tags: { name: "http://test.k6.io/ Aggregated"}});
        }
        let checkRes = check(res, {
            "Homepage body size is 11026 bytes": (r) => r.body.length === 11026,
            "Homepage welcome header present": (r) => r.body.indexOf("Welcome to the k6.io demo site!") !== -1
        });
```

记录检查失败：

记录到第一个字节的时间，并用URL标记它，以便能够在Insights中过滤结果。

```js
        checkFailureRate.add(!checkRes);
        timeToFirstByte.add(res.timings.waiting, { ttfbURL: res.url });

        group("Static assets", function() {
            let res = http.batch([
                ["GET", "http://test.k6.io/static/css/site.css", {}, { tags: { staticAsset: "yes" } }],
                ["GET", "http://test.k6.io/static/js/prisms.js", {}, { tags: { staticAsset: "yes" } }]
            ]);
            checkRes = check(res[0], {
                "Is stylesheet 4859 bytes?": (r) => r.body.length === 4859,
            });

            checkFailureRate.add(!checkRes);

            timeToFirstByte.add(res[0].timings.waiting, { ttfbURL: res[0].url, staticAsset: "yes" });
            timeToFirstByte.add(res[1].timings.waiting, { ttfbURL: res[1].url, staticAsset: "yes" });
        });

    });
```

从响应中提取CSRF：

```js
        let res = http.get("http://test.k6.io/my_messages.php");
        let checkRes = check(res, {
            "Users should not be auth'd. Is unauthorized header present?": (r) => r.body.indexOf("Unauthorized") !== -1
        });

        const vars = {};

        vars["csrftoken"] = res
            .html()
            .find("input[name=csrftoken]")
            .first()
            .attr("value");    
```

记录检查失败：

```js
checkFailureRate.add(!checkRes);

let position = Math.floor(Math.random()*loginData.users.length);
let credentials = loginData.users[position];

res = http.post("http://test.k6.io/login.php", { login: credentials.username, password: credentials.password, redir: '1', csrftoken: `${vars["csrftoken"]}` });
checkRes = check(res, {"is logged in welcome header present": (r) => r.body.indexOf("Welcome, admin!") !== -1
});
```

记录成功：

```js
if (checkRes) {
      successfulLogins.add(1);
}
```

记录到第一个字节的时间，并用URL标记它，以便能够在Insights中过滤结果：

```js
     timeToFirstByte.add(res.timings.waiting, { ttfbURL: res.url });
     sleep(10);
});
```