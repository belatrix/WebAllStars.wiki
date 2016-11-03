<h2><a id="user-content-comments" class="anchor" href="#comments" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Comments</h2>

<h3><a id="user-content-jsdoc" class="anchor" href="#jsdoc" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>jsDoc</h3>

<ul>
<li><p>If planning to produce documentation, use <a href="http://usejsdoc.org/"><code>jsDoc</code></a> syntax to document function names, description, params and returns. Use <code>@namespace</code> and <code>@memberOf</code> to match your app structure.</p>

<p><em>Why?</em>: You can generate (and regenerate) documentation from your code, instead of writing it from scratch.</p>

<p><em>Why?</em>: Provides consistency using a common industry tool.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/**</span>
<span class="pl-c"> * Logger Factory</span>
<span class="pl-c"> * <span class="pl-k">@namespace</span> Factories</span>
<span class="pl-c"> */</span>
(<span class="pl-k">function</span>() {
  angular
      .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app<span class="pl-pds">'</span></span>)
      .<span class="pl-en">factory</span>(<span class="pl-s"><span class="pl-pds">'</span>logger<span class="pl-pds">'</span></span>, logger);

  <span class="pl-c">/**</span>
<span class="pl-c">   * <span class="pl-k">@namespace</span> Logger</span>
<span class="pl-c">   * <span class="pl-k">@desc</span> Application wide logger</span>
<span class="pl-c">   * @memberOf Factories</span>
<span class="pl-c">   */</span>
  <span class="pl-k">function</span> <span class="pl-en">logger</span>(<span class="pl-smi">$log</span>) {
      <span class="pl-k">var</span> service <span class="pl-k">=</span> {
         logError<span class="pl-k">:</span> logError
      };
      <span class="pl-k">return</span> service;

      <span class="pl-c">////////////</span>

      <span class="pl-c">/**</span>
<span class="pl-c">       * <span class="pl-k">@name</span> logError</span>
<span class="pl-c">       * <span class="pl-k">@desc</span> Logs errors</span>
<span class="pl-c">       * <span class="pl-k">@param</span> <span class="pl-en">{String}</span> <span class="pl-smi">msg</span> Message to log</span>
<span class="pl-c">       * <span class="pl-k">@returns</span> <span class="pl-en">{String}</span></span>
<span class="pl-c">       * @memberOf Factories.Logger</span>
<span class="pl-c">       */</span>
      <span class="pl-k">function</span> <span class="pl-en">logError</span>(<span class="pl-smi">msg</span>) {
          <span class="pl-k">var</span> loggedMsg <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">'</span>Error: <span class="pl-pds">'</span></span> <span class="pl-k">+</span> msg;
          <span class="pl-smi">$log</span>.<span class="pl-en">error</span>(loggedMsg);
          <span class="pl-k">return</span> loggedMsg;
      };
  }
})();</pre></div></li>
</ul>