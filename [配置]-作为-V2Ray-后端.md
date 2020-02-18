      <h1 class="flex-auto min-width-0 mb-2 mb-md-0 mr-0 mr-md-2 gh-header-title">[配置] 作为 V2Ray 后端</h1>

        <div class="mt-0 mt-lg-1 flex-shrink-0 gh-header-actions">
          <a href="https://github.com/v2rayv3/pay-v2ray-sspanel-v3-mod_Uim-plugin/wiki/%5B%E9%85%8D%E7%BD%AE%5D-%E4%BD%9C%E4%B8%BA-V2Ray-%E5%90%8E%E7%AB%AF#wiki-pages-box" class="d-md-none ">Jump to bottom</a>

        </div>
    </div>

    <div class="mt-2 mt-md-1 pb-3 gh-header-meta">
      Rico edited this page <relative-time datetime="2019-10-31T05:44:48Z" class="no-wrap">Oct 31, 2019</relative-time>
      ·
      <a href="https://github.com/v2rayv3/pay-v2ray-sspanel-v3-mod_Uim-plugin/wiki/%5B%E9%85%8D%E7%BD%AE%5D-%E4%BD%9C%E4%B8%BA-V2Ray-%E5%90%8E%E7%AB%AF/_history" class="muted-link">
        18 revisions
      </a>
    </div>

  <div id="wiki-content" class="d-flex flex-column flex-md-row">
    <div id="wiki-body" class="mt-4 flex-auto min-width-0 gollum-markdown-content">
        <div class="markdown-body">
          <p>作为 V2Ray 后端支持 TCP、KCP、WS 等协议。</p>
<p>WS + TLS，TLS 可以自动配置 (由 acme.sh 提供)。</p>
<p>如果需要 Caddy 或者 Nginx 来反向代理，请将第一个端口设定为 0，让程序切成本地监听。</p>
<p>V2Ray 的 Grpc API 接口默认是 2333 (这 2333 不是连接端口)。</p>
<h2>
<a id="user-content-注意" class="anchor" href="https://github.com/v2rayv3/pay-v2ray-sspanel-v3-mod_Uim-plugin/wiki/%5B%E9%85%8D%E7%BD%AE%5D-%E4%BD%9C%E4%B8%BA-V2Ray-%E5%90%8E%E7%AB%AF#%E6%B3%A8%E6%84%8F" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>注意</h2>
<p><strong>该 WIKI 的维护者并不是文科生或者专业的文案工作者，因此该 WIKI 可能晦涩难懂。</strong></p>
<p><strong>但是当你无法理解文档中的部分内容时，在向任何人提问之前，你应该先尝试以每秒 2 字的速度逐字大声朗读文档、这会帮助你耐心地阅读文档。</strong></p>
<p><strong>所有被提问到该后端安装使用问题的人，也应该先对提问者提出大声朗读该 WIKI 的要求。</strong></p>
<p><em>—— 摘抄自 <a href="https://koolclash.js.org/" rel="nofollow">KoolClash</a></em></p>
<h2>
<a id="user-content-节点配置" class="anchor" href="https://github.com/v2rayv3/pay-v2ray-sspanel-v3-mod_Uim-plugin/wiki/%5B%E9%85%8D%E7%BD%AE%5D-%E4%BD%9C%E4%B8%BA-V2Ray-%E5%90%8E%E7%AB%AF#%E8%8A%82%E7%82%B9%E9%85%8D%E7%BD%AE" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>节点配置</h2>
<p>添加一个节点。</p>
<p>节点地址的填写格式请查看下方。</p>
<p>节点类型为 <strong>V2Ray</strong> 或 <strong>V2Ray 中转</strong>。</p>
<h2>
<a id="user-content-节点地址" class="anchor" href="https://github.com/v2rayv3/pay-v2ray-sspanel-v3-mod_Uim-plugin/wiki/%5B%E9%85%8D%E7%BD%AE%5D-%E4%BD%9C%E4%B8%BA-V2Ray-%E5%90%8E%E7%AB%AF#%E8%8A%82%E7%82%B9%E5%9C%B0%E5%9D%80" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>节点地址</h2>
<p><strong>建议修改数据库节点地址的数据可容纳大小，防止太长无法加入</strong></p>
<p><strong>以下是节点地址的基本格式：</strong></p>
<blockquote>
<p>没有CDN的域名或者IP;外部端口;AlterId;协议层;附加协议;额外参数</p>
</blockquote>
<p><strong>目前逻辑：</strong></p>
<ul>
<li>如果外部端口是 0 或者为空，则默认监听本地 [127.0.0.1:inside_port] (inside_port 下方有解释)</li>
<li>如果外部端口不是 0，则监听 [0.0.0.0:外部端口]，此时无需 inside_port</li>
<li>目前默认支持直接自动tls配置，和加载指定目录的tls证书(需要将证书放在CertFile: "/data/ssl/fullchain.cer",KeyFile: "/data/ssl/key.key", docker 请做好文件映射，不懂的可以谷歌)。 或者也可以使用 Caddy 来提供 TLS，控制代码不会生成 TLS 相关的配置。Caddyfile 可以在本项目的 <a href="https://github.com/rico93/pay-v2ray-sspanel-v3-mod_Uim-plugin/blob/master/Docker/Caddy_V2ray/Caddyfile">/Docker/Caddy_V2ray/Caddyfile</a> 文件中看到</li>
<li>若 outside_port <strong>存在</strong>，则 PHP 端会在生成订阅时候使用 outside_port 覆盖 port</li>
</ul>
<p><strong>额外参数：</strong></p>
<p><em>额外参数使用 "|" 来分隔。</em></p>
<ul>
<li>
<strong>inside_port</strong>  为内部监听端口，当宿主机安装多个后端时，请确保每个不一样</li>
<li>
<strong>outside_port</strong> 用于重写外部端口，当使用 WS + TLS 协议或 NAT 类型节点试使用</li>
<li>
<strong>path</strong> 为访问路径，当协议为 WS 时使用。</li>
<li>
<strong>host</strong> 用于定义 headers，当协议为 WS 时使用。</li>
<li>
<strong>server</strong> 用于当节点藏在 CDN 后时覆盖第一个地址</li>
</ul>
<p><strong>配置示例：</strong></p>
<pre><code>// TCP 示例
非CDN域名或者ip;非0;2;tcp

// TCP + TLS 示例
非CDN域名或者ip;非0;2;tcp;tls

// WS
非CDN域名或者ip;8080;2;ws;;path=/v2ray|host=这里可以用加了CDN的域名

// WS + CDN
非CDN域名或者ip;8080;2;ws;;path=/v2ray|server=这里用加了CDN的域名|host=这里用加了CDN的域名

// WS + TLS (自动配置）
非CDN且将要做TLS域名或者ip;非0;2;tls;ws;path=/v2ray|host=非CDN且要TLS域名


// WS + TLS (自动配置）+CDN
非CDN域名或者ip;非0;2;tls;ws;path=/v2ray|host=这里用加了CDN的域名|server=这里用加了CDN的域名

// WS + TLS (Caddy 提供)
非CDN域名或者ip;0;2;tls;ws;path=/v2ray|host=非CDN且要TLS域名|inside_port=10550|outside_port=443

// WS + TLS (Caddy 提供)+CDN
非CDN域名或者ip;0;2;tls;ws;path=/v2ray|host=这里用加了CDN的域名|inside_port=10550|outside_port=443|server=这里用加了CDN的域名


// nat🐔 ws
非CDN域名或者ip;非0;2;ws;;path=/v2ray|host=这里可以用加了CDN的域名

// nat🐔 ws + tls (自动配置)，因为部分商家并不提供 80 &amp; 443 访问，所以请考虑手动申请 SSL 证书
非CDN域名且将要作tls的域名或者ip;非0;2;tls;ws;path=/v2ray|host=将要做tls的域名


// nat🐔 ws + tls (自动配置)+CDN，因为部分商家并不提供 80 &amp; 443 访问，所以请考虑手动申请 SSL 证书
非CDN域名或者ip;非0;2;tls;ws;path=/v2ray|host=这里用加了CDN且将要tls的域名|server=这里用加了CDN且将要tls的域名


// nat🐔 ws + tls (Caddy 提供)，因为部分商家并不提供 80 &amp; 443 访问，所以请考虑手动申请 SSL 证书
非CDN域名或者ip;0;2;tls;ws;path=/v2ray|host=将要tls的域名|inside_port=10550|outside_port=11120



// nat🐔 ws + tls (Caddy 提供)+CDN，因为部分商家并不提供 80 &amp; 443 访问，所以请考虑手动申请 SSL 证书
非CDN域名或者ip;0;2;tls;ws;path=/v2ray|host=这里用加了CDN切将要tls的域名|inside_port=10550|outside_port=11120|server=这里用加了CDN切将要的域名


// 以下为 KCP 示例部分，支持所有 V2Ray 的 type：

// none: 默认值，不进行伪装，发送的数据是没有特征的数据包。
非CDN域名或者ip;非0;2;kcp;noop

// srtp: 伪装成 SRTP 数据包，会被识别为视频通话数据（如 FaceTime）。
非CDN域名或者ip;非0;2;kcp;srtp

// utp: 伪装成 uTP 数据包，会被识别为 BT 下载数据。
非CDN域名或者ip;非0;2;kcp;utp

// wechat-video: 伪装成微信视频通话的数据包。
非CDN域名或者ip;非0;2;kcp;wechat-video

// dtls: 伪装成 DTLS 1.2 数据包。
非CDN域名或者ip;非0;2;kcp;dtls

// wireguard: 伪装成 WireGuard 数据包(并不是真正的 WireGuard 协议) 。
非CDN域名或者ip;非0;2;kcp;wireguard
</code></pre>
<h2>
<a id="user-content-关于节点使用-cdn-的说明" class="anchor" href="https://github.com/v2rayv3/pay-v2ray-sspanel-v3-mod_Uim-plugin/wiki/%5B%E9%85%8D%E7%BD%AE%5D-%E4%BD%9C%E4%B8%BA-V2Ray-%E5%90%8E%E7%AB%AF#%E5%85%B3%E4%BA%8E%E8%8A%82%E7%82%B9%E4%BD%BF%E7%94%A8-cdn-%E7%9A%84%E8%AF%B4%E6%98%8E" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>关于节点使用 CDN 的说明</h2>
<p>首先准备两个域名，此处使用下方两个域名做示例：</p>
<ul>
<li>ip.gov.com</li>
<li>cdn.gov.com</li>
</ul>
<p><em>ip.gov.com 仅作为节点 DDNS 域名，如您的节点无 IP 变化，可直接填写 IP</em></p>
<p>将上面两个域名通过 A 记录指向节点服务器的 IP。</p>
<p>随后添加一个节点，地址示例如下：</p>
<pre><code>ip.gov.com;0;2;tls;ws;path=/v2ray|host=cdn.gov.com|inside_port=10550|server=cdn.gov.com|outside_port=443
</code></pre>
<p>再通过 docker-compose 安装后端，使用 Caddy_V2ray。</p>
<p>此时测试连接该节点，如连接正常则表示证书申请成功且启动成功，此时可以继续下方的步骤。</p>
<p>登录你的域名解析服务商，将 cdn.gov.com 指向由 CDN 服务商提供的 CNAME 域名。</p>

        </div>