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

