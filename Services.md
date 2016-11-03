<h3><a id="user-content-singletons" class="anchor" href="#singletons" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Singletons</h3>
<ul>
<li><p>Services are instantiated with the <code>new</code> keyword, use <code>this</code> for public methods and variables. Since these are so similar to factories, use a factory instead for consistency.</p>

<p>Note: <a href="https://docs.angularjs.org/guide/services">All Angular services are singletons</a>. This means that there is only one instance of a given service per injector.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">// service</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app<span class="pl-pds">'</span></span>)
    .<span class="pl-en">service</span>(<span class="pl-s"><span class="pl-pds">'</span>logger<span class="pl-pds">'</span></span>, logger);

<span class="pl-k">function</span> <span class="pl-en">logger</span>() {
  <span class="pl-v">this</span>.<span class="pl-en">logError</span> <span class="pl-k">=</span> <span class="pl-k">function</span>(<span class="pl-smi">msg</span>) {
    <span class="pl-c">/* */</span>
  };
}</pre></div>

<div class="highlight highlight-source-js"><pre><span class="pl-c">// factory</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app<span class="pl-pds">'</span></span>)
    .<span class="pl-en">factory</span>(<span class="pl-s"><span class="pl-pds">'</span>logger<span class="pl-pds">'</span></span>, logger);

<span class="pl-k">function</span> <span class="pl-en">logger</span>() {
    <span class="pl-k">return</span> {
        <span class="pl-en">logError</span><span class="pl-k">:</span> <span class="pl-k">function</span>(<span class="pl-smi">msg</span>) {
          <span class="pl-c">/* */</span>
        }
   };
}</pre></div></li>
</ul>