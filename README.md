# Chromium Fingerprint Override Usage

本文档说明当前源码中新增的浏览器指纹覆盖命令行参数、编译方式、启动脚本示例和验证方法。

## 编译

生成构建目录：

```cmd
gn gen out\Release --args="is_debug=false is_component_build=false symbol_level=0 blink_symbol_level=0"
```

完整编译 Chrome：

```cmd
autoninja -C out\Release chrome
```

只验证本次指纹相关改动的主要 target：

```cmd
autoninja -C out\Release third_party/blink/renderer/core:core third_party/blink/renderer/modules:modules third_party/blink/common:common content/browser:browser
```

## Windows CMD 启动示例

```cmd
out\Release\chrome.exe ^
  --user-data-dir=E:\chromium-dev\test-profile ^
  --proxy-server=socks5://127.0.0.1:1080 ^
  --proxy-bypass-list="<-loopback>" ^
  --disable-quic ^
  --dns-prefetch-disable ^
  --disable-features=AsyncDns,DnsOverHttps,UseDnsHttpsSvcbAlpn ^
  --host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE 127.0.0.1" ^
  --force-webrtc-ip-handling-policy=disable_non_proxied_udp ^
  --override-os-fingerprint=windows ^
  --override-navigator-user-agent-version=126.0.6478.127 ^
  --override-screen-size=1920x1080 ^
  --override-viewport-size=1365x768 ^
  --override-device-pixel-ratio=1 ^
  --override-navigator-hardware-concurrency=8 ^
  --override-navigator-device-memory=8 ^
  --override-navigator-languages=en-US,en ^
  --override-timezone=America/New_York ^
  --override-webgl-vendor="Intel Inc." ^
  --override-webgl-renderer="Intel Iris OpenGL Engine" ^
  --override-max-touch-points=0 ^
  --disable-navigator-webdriver ^
  --lang=en-US
```

## 批处理脚本示例

保存为 `start_chrome_fingerprint.bat`：

```bat
@echo off
set CHROME=E:\chromium-dev\chromium\src\out\Release\chrome.exe
set PROFILE=E:\chromium-dev\profiles\profile-001
set PROXY=socks5://127.0.0.1:1080

"%CHROME%" ^
  --user-data-dir="%PROFILE%" ^
  --proxy-server="%PROXY%" ^
  --proxy-bypass-list="<-loopback>" ^
  --disable-quic ^
  --dns-prefetch-disable ^
  --disable-features=AsyncDns,DnsOverHttps,UseDnsHttpsSvcbAlpn ^
  --host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE 127.0.0.1" ^
  --force-webrtc-ip-handling-policy=disable_non_proxied_udp ^
  --override-os-fingerprint=windows ^
  --override-navigator-user-agent-version=126.0.6478.127 ^
  --override-screen-size=1920x1080 ^
  --override-viewport-size=1365x768 ^
  --override-device-pixel-ratio=1 ^
  --override-navigator-hardware-concurrency=8 ^
  --override-navigator-device-memory=8 ^
  --override-navigator-languages=en-US,en ^
  --override-timezone=America/New_York ^
  --override-webgl-vendor="Intel Inc." ^
  --override-webgl-renderer="Intel Iris OpenGL Engine" ^
  --override-max-touch-points=0 ^
  --disable-navigator-webdriver ^
  --lang=en-US
```

## 指纹覆盖参数

| 参数 | 示例 | 覆盖内容 |
| --- | --- | --- |
| `--override-os-fingerprint` | `windows` | OS 相关指纹，支持 `windows`、`macos`、`linux`、`android`、`ios` |
| `--override-navigator-user-agent-version` | `126.0.6478.127` | `navigator.userAgent`、`navigator.appVersion`、UA-CH Chrome/Chromium 版本 |
| `--override-screen-size` | `1920x1080` | `screen.width`、`screen.height`、`screen.availWidth`、`screen.availHeight` |
| `--override-viewport-size` | `1365x768` | `innerWidth`、`innerHeight`、`outerWidth`、`outerHeight`、`visualViewport.width/height` |
| `--override-device-pixel-ratio` | `1` | `window.devicePixelRatio`、DPR 相关计算和 Client Hints |
| `--override-navigator-hardware-concurrency` | `8` | `navigator.hardwareConcurrency` |
| `--override-navigator-device-memory` | `8` | `navigator.deviceMemory` |
| `--override-navigator-languages` | `en-US,en` | `navigator.language`、`navigator.languages`、导航/重定向/子资源 `Accept-Language` |
| `--override-timezone` | `America/New_York` | `Intl.DateTimeFormat().resolvedOptions().timeZone`、`Date#getTimezoneOffset()` 相关时区 |
| `--override-webgl-vendor` | `Intel Inc.` | WebGL `UNMASKED_VENDOR_WEBGL` |
| `--override-webgl-renderer` | `Intel Iris OpenGL Engine` | WebGL `UNMASKED_RENDERER_WEBGL` |
| `--override-max-touch-points` | `0` | `navigator.maxTouchPoints` |
| `--disable-navigator-webdriver` | 无值 | 强制 `navigator.webdriver` 返回 `false` |

## 代理和防泄露参数

| 参数 | 作用 |
| --- | --- |
| `--proxy-server=socks5://127.0.0.1:1080` | 指定代理服务器 |
| `--proxy-bypass-list="<-loopback>"` | 避免默认绕过本地地址规则 |
| `--disable-quic` | 禁用 QUIC，避免绕过部分 HTTP/SOCKS 代理路径 |
| `--dns-prefetch-disable` | 禁用 DNS 预解析 |
| `--disable-features=AsyncDns,DnsOverHttps,UseDnsHttpsSvcbAlpn` | 禁用异步 DNS、DoH、HTTPS/SVCB 相关解析能力 |
| `--host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE 127.0.0.1"` | 阻止浏览器直接解析目标域名，仅排除本地代理 IP |
| `--force-webrtc-ip-handling-policy=disable_non_proxied_udp` | 限制 WebRTC 非代理 UDP 泄露 |

注意：如果代理地址是域名，需要在 `--host-resolver-rules` 中增加 `EXCLUDE 代理域名`，否则 Chrome 无法解析代理服务器。

## DevTools 验证脚本

打开 DevTools Console 执行：

```js
(async () => {
  const canvas = document.createElement('canvas');
  const gl = canvas.getContext('webgl') || canvas.getContext('experimental-webgl');
  const debugInfo = gl && gl.getExtension('WEBGL_debug_renderer_info');

  console.table({
    userAgent: navigator.userAgent,
    appVersion: navigator.appVersion,
    platform: navigator.platform,
    hardwareConcurrency: navigator.hardwareConcurrency,
    deviceMemory: navigator.deviceMemory,
    language: navigator.language,
    languages: navigator.languages.join(','),
    webdriver: navigator.webdriver,
    maxTouchPoints: navigator.maxTouchPoints,
    timezone: Intl.DateTimeFormat().resolvedOptions().timeZone,
    timezoneOffset: new Date().getTimezoneOffset(),
    screen: `${screen.width}x${screen.height}`,
    availScreen: `${screen.availWidth}x${screen.availHeight}`,
    viewport: `${innerWidth}x${innerHeight}`,
    outer: `${outerWidth}x${outerHeight}`,
    visualViewport: `${visualViewport.width}x${visualViewport.height}`,
    devicePixelRatio,
    webglVendor: debugInfo ? gl.getParameter(debugInfo.UNMASKED_VENDOR_WEBGL) : null,
    webglRenderer: debugInfo ? gl.getParameter(debugInfo.UNMASKED_RENDERER_WEBGL) : null,
  });

  if (navigator.userAgentData) {
    console.log(await navigator.userAgentData.getHighEntropyValues([
      'platform',
      'platformVersion',
      'architecture',
      'bitness',
      'uaFullVersion',
      'fullVersionList',
      'formFactors',
      'wow64',
    ]));
  }
})();
```

## 使用建议

- `--user-data-dir` 建议每个配置使用独立目录，避免旧 Profile 缓存、扩展或权限状态影响结果。
- OS、UA、UA-CH、语言、时区、DPR、分辨率需要组合一致。例如 Windows + `America/New_York` + `en-US,en` 更自然。
- `--override-screen-size` 表示屏幕尺寸，`--override-viewport-size` 表示页面视口尺寸，两者不要设置成完全相同更接近真实浏览器。
- WebGL vendor/renderer 要和 OS/硬件组合一致，避免出现 Windows UA 但 WebGL 显示 Apple GPU 这类冲突。
- Canvas/Audio 指纹当前未实现覆盖，建议后续做稳定噪声，不建议每次随机。
