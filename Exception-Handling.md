<h2><a id="user-content-exception-handling" class="anchor" href="#exception-handling" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Exception Handling</h2>
<h3><a id="user-content-decorators" class="anchor" href="#decorators" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>decorators</h3>
<ul>
<li><p>Use a <a href="https://docs.angularjs.org/api/auto/service/$provide#decorator">decorator</a>, at config time using the <a href="https://docs.angularjs.org/api/auto/service/$provide"><code>$provide</code></a> service, on the <a href="https://docs.angularjs.org/api/ng/service/$exceptionHandler"><code>$exceptionHandler</code></a> service to perform custom actions when exceptions occur.</p>

<p><em>Why?</em>: Provides a consistent way to handle uncaught Angular exceptions for development-time or run-time.</p>

<p>Note: Another option is to override the service instead of using a decorator. This is a fine option, but if you want to keep the default behavior and extend it a decorator is recommended.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* recommended */</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>blocks.exception<span class="pl-pds">'</span></span>)
    .<span class="pl-en">config</span>(exceptionConfig);

<span class="pl-smi">exceptionConfig</span>.<span class="pl-smi">$inject</span> <span class="pl-k">=</span> [<span class="pl-s"><span class="pl-pds">'</span>$provide<span class="pl-pds">'</span></span>];

<span class="pl-k">function</span> <span class="pl-en">exceptionConfig</span>(<span class="pl-smi">$provide</span>) {
    <span class="pl-smi">$provide</span>.<span class="pl-en">decorator</span>(<span class="pl-s"><span class="pl-pds">'</span>$exceptionHandler<span class="pl-pds">'</span></span>, extendExceptionHandler);
}

<span class="pl-smi">extendExceptionHandler</span>.<span class="pl-smi">$inject</span> <span class="pl-k">=</span> [<span class="pl-s"><span class="pl-pds">'</span>$delegate<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>toastr<span class="pl-pds">'</span></span>];

<span class="pl-k">function</span> <span class="pl-en">extendExceptionHandler</span>(<span class="pl-smi">$delegate</span>, <span class="pl-smi">toastr</span>) {
    <span class="pl-k">return</span> <span class="pl-k">function</span>(<span class="pl-smi">exception</span>, <span class="pl-smi">cause</span>) {
        <span class="pl-en">$delegate</span>(exception, cause);
        <span class="pl-k">var</span> errorData <span class="pl-k">=</span> {
            exception<span class="pl-k">:</span> exception,
            cause<span class="pl-k">:</span> cause
        };
        <span class="pl-c">/**</span>
<span class="pl-c">         * Could add the error to a service's collection,</span>
<span class="pl-c">         * add errors to $rootScope, log errors to remote web server,</span>
<span class="pl-c">         * or log locally. Or throw hard. It is entirely up to you.</span>
<span class="pl-c">         * throw exception;</span>
<span class="pl-c">         */</span>
        <span class="pl-smi">toastr</span>.<span class="pl-en">error</span>(<span class="pl-smi">exception</span>.<span class="pl-smi">msg</span>, errorData);
    };
}</pre></div></li>
</ul>