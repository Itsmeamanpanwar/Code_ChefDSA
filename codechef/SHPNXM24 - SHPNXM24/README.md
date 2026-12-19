<h2><a href="https://www.codechef.com/learn/course/cpp-development/XQWULA/problems/SHPNXM24" target="_blank" rel="noopener noreferrer">SHPNXM24 — SHPNXM24</a></h2>

| | |
|---|---|
| **Difficulty** | Beginner |
| **Language** | C++ |
| **Verdict** | ✅ Accepted |
| **Problem Link** | [CodeChef SHPNXM24](https://www.codechef.com/learn/course/cpp-development/XQWULA/problems/SHPNXM24) |

## Topics
_No tags available_

---

## Problem Statement

<div class="_problemStatementWrapper_bh3c4_33"><div class="_problemBodyContent_bh3c4_71"><h3 class="notranslate">Character Logger System</h3><p>A sensor-based system records status indicators as single characters—such as <code>'A'</code> for active and <code>'#'</code> for fault mode. Observe the code and identify the correct output.</p>
<pre class="language-cpp" tabindex="0"><code class="language-cpp"><span class="token macro property"><span class="token directive-hash">#</span><span class="token directive keyword">include</span> <span class="token string"><iostream></span></span>
<span class="token keyword">using</span> <span class="token keyword">namespace</span> std<span class="token punctuation">;</span>

<span class="token keyword">int</span> <span class="token function">main</span><span class="token punctuation">(</span><span class="token punctuation">)</span> <span class="token punctuation">{</span>
    <span class="token keyword">char</span> status <span class="token operator">=</span> <span class="token char">'A'</span><span class="token punctuation">;</span>
    <span class="token keyword">char</span> alert <span class="token operator">=</span> <span class="token char">'#'</span><span class="token punctuation">;</span>

    cout <span class="token operator"><<</span> <span class="token string">"System Status: "</span> <span class="token operator"><<</span> status <span class="token operator"><<</span> endl<span class="token punctuation">;</span>
    cout <span class="token operator"><<</span> <span class="token string">"Alert Mode: "</span> <span class="token operator"><<</span> alert <span class="token operator"><<</span> endl<span class="token punctuation">;</span>

    <span class="token keyword">return</span> <span class="token number">0</span><span class="token punctuation">;</span>
<span class="token punctuation">}</span>
</code></pre>
<hr>
<p><strong>What will be the output?</strong></p>
<p><strong>A.</strong></p>
<pre class="language-default" tabindex="0"><code class="language-default">System Status: 'A'
Alert Mode: '#'
</code></pre>
<p><strong>B.</strong></p>
<pre class="language-default" tabindex="0"><code class="language-default">System Status: A
Alert Mode: #
</code></pre>
<p><strong>C.</strong></p>
<pre class="language-default" tabindex="0"><code class="language-default">System Status: 65
Alert Mode: 35
</code></pre>
<p><strong>D.</strong></p>
<pre class="language-default" tabindex="0"><code class="language-default">Compilation error
</code></pre><div></div></div></div>