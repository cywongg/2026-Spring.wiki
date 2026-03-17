~~~
<div class="Message_messageTextContainer__w64Sc"><div class="Message_selectableText__SQ8WH"><div class="Markdown_markdownContainer__Tz3HQ"><div class="Prose_prose__7AjXb Prose_presets_prose__H9VRM Prose_presets_theme-hi-contrast__LQyM9"><h2>6. Is This Only for C Code?</h2>
<p><strong>No, but C is where these system calls originate.</strong> The <code>socket()</code>, <code>bind()</code>, <code>listen()</code>, <code>accept()</code>, <code>send()</code>, <code>recv()</code> functions are <strong>POSIX system calls</strong> — they're part of the operating system's API (Linux, macOS, etc.). They happen to be exposed as C functions because the OS kernel is written in C.</p>
<p>However, <strong>every language</strong> that does networking ultimately calls these same system calls under the hood:</p>
<div role="region" tabindex="0" class="MarkdownTable_tableContainer__2k5Kh">
Language | What you write | What happens underneath
-- | -- | --
C | socket(), bind(), listen(), accept() | Direct system calls
Python | socket.socket(), socket.bind(), socket.listen() | Python's socket module wraps the C system calls
Java | new ServerSocket(8080) | JVM calls native C code → system calls
Go | net.Listen("tcp", ":8080") | Go runtime calls system calls
Node.js | http.createServer() | libuv (C library) calls system calls

</div>
<p>The relationship:</p>
<div class="MarkdownCodeBlock_container__nRn2j"><div class="MarkdownCodeBlock_codeBlock__rvLec force-dark"><div class="MarkdownCodeBlock_codeHeaderCodeReferencing__4xrRh"><div class="MarkdownCodeBlock_languageName__4_BF8"></div></div><div class="" data-collapsed="unknown"><pre class="MarkdownCodeBlock_preTag__QMZEO MarkdownCodeBlock_horizontalScrollable__aGZiW" style="display: block; overflow-x: auto; background: rgb(43, 43, 43); color: rgb(248, 248, 242); padding: 0.5em;"><code class="language-ebnf" style="white-space: pre;"><span style="color: rgb(255, 215, 0);">Without TLS</span><span>:          With TLS:
</span><span></span><span style="color: rgb(255, 215, 0);">  HTTP                  HTTPS</span><span>
</span>   ↓                     ↓
<span></span><span style="color: rgb(255, 215, 0);">  TCP                  TLS</span><span>/SSL
</span>   ↓                     ↓
<span></span><span style="color: rgb(255, 215, 0);">  IP                    TCP</span><span>
</span>                         ↓
<span></span><span style="color: rgb(255, 215, 0);">                        IP</span><span>
</span></code></pre></div><div class="MarkdownCodeBlock_codeFooterPoePython__8QxYT"><div class="MarkdownCodeBlock_codeFooterLeftSection__6yrgP"></div><div class="MarkdownCodeBlock_codeFooterRightSection__9Hz_z"><button class="button_root__TL8nv button_secondary___dIDW button_sm__hWzjK button_center__RsQ_o button_showIconOnly-always__05Gb5 MarkdownCodeBlock_codeActionButton__xJBAg" type="button" data-theme="secondary"><svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m21.205 7.556-5.291-5.265A.995.995 0 0 0 15.209 2h-6.5a1 1 0 0 0-1 1v2.235h2V4h4.503v4.265a1 1 0 0 0 1 1H19.5v5.5h-1.209v2H20.5a1 1 0 0 0 1-1v-7.5a.998.998 0 0 0-.295-.709Zm-4.993-2.147 1.865 1.856h-1.865V5.409Z"></path><path d="m15.996 12.791-5.291-5.265a1 1 0 0 0-.705-.29H3.5a1 1 0 0 0-1 1V21a1 1 0 0 0 1 1h11.791a1 1 0 0 0 1-1v-7.5a1 1 0 0 0-.295-.709Zm-4.993-2.147 1.865 1.856h-1.865v-1.856ZM4.5 20V9.235h4.503V13.5a1 1 0 0 0 1 1h4.288V20H4.5Z"></path></svg><span class="button_label__mCaDf"></span></button></div></div></div></div>
<ul>
<li><strong>TCP alone</strong> (what you're doing in Project 3): Data is sent in plain text. Anyone on the network could theoretically read it. Fine for learning and local development.</li>
<li><strong>TCP + TLS</strong> (HTTPS, secure APIs): Data is encrypted. This is what you'd use in production.</li>
</ul>
<p>In the context of this project, you're implementing a <strong>raw TCP connection</strong> with no encryption — which is correct for learning the fundamentals. The three-way handshake you're implementing (<code>HELLO X</code> → <code>HELLO Y</code> → <code>HELLO Z</code>) is a simplified version of what TCP does at the transport layer to establish a connection (SYN → SYN-ACK → ACK).</p>
<p>TLS adds its <strong>own</strong> handshake on top of TCP (certificate exchange, key negotiation, etc.), which is a whole additional layer of complexity that frameworks like Spring Boot handle for you when you configure HTTPS.</p></div></div></div></div><div class="Message_messageMetadataContainer__nBPq7"><span class="Message_messageMetadataText__FxY5_"></span></div>
~~~