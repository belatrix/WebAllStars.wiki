<h2><a id="user-content-manual-annotating-for-dependency-injection" class="anchor" href="#manual-annotating-for-dependency-injection" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Manual Annotating for Dependency Injection</h2>

<h3><a id="user-content-unsafe-from-minification" class="anchor" href="#unsafe-from-minification" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>UnSafe from Minification</h3>
<ul>
<li><p>Avoid using the shortcut syntax of declaring dependencies without using a minification-safe approach.</p>

<p><em>Why?</em>: The parameters to the component (e.g. controller, factory, etc) will be converted to mangled variables. For example, <code>common</code> and <code>dataservice</code> may become <code>a</code> or <code>b</code> and not be found by Angular.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* avoid - not minification-safe*/</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app<span class="pl-pds">'</span></span>)
    .<span class="pl-en">controller</span>(<span class="pl-s"><span class="pl-pds">'</span>DashboardController<span class="pl-pds">'</span></span>, DashboardController);

<span class="pl-k">function</span> <span class="pl-en">DashboardController</span>(<span class="pl-smi">common</span>, <span class="pl-smi">dataservice</span>) {
}</pre></div>

<p>This code may produce mangled variables when minified and thus cause runtime errors.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* avoid - not minification-safe*/</span>
<span class="pl-smi">angular</span>.<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app<span class="pl-pds">'</span></span>).<span class="pl-en">controller</span>(<span class="pl-s"><span class="pl-pds">'</span>DashboardController<span class="pl-pds">'</span></span>, d);<span class="pl-k">function</span> <span class="pl-en">d</span>(<span class="pl-smi">a</span>, <span class="pl-smi">b</span>) { }</pre></div></li>
</ul>

<h3><a id="user-content-manually-identify-dependencies" class="anchor" href="#manually-identify-dependencies" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Manually Identify Dependencies</h3>

<ul>
<li><p>Use <code>$inject</code> to manually identify your dependencies for Angular components.</p>

<p><em>Why?</em>: This technique mirrors the technique used by <a href="https://github.com/olov/ng-annotate"><code>ng-annotate</code></a>, which I recommend for automating the creation of minification safe dependencies. If <code>ng-annotate</code> detects injection has already been made, it will not duplicate it.</p>

<p><em>Why?</em>: This safeguards your dependencies from being vulnerable to minification issues when parameters may be mangled. For example, <code>common</code> and <code>dataservice</code> may become <code>a</code> or <code>b</code> and not be found by Angular.</p>

<p><em>Why?</em>: Avoid creating in-line dependencies as long lists can be difficult to read in the array. Also it can be confusing that the array is a series of strings while the last item is the component's function.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* avoid */</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app<span class="pl-pds">'</span></span>)
    .<span class="pl-en">controller</span>(<span class="pl-s"><span class="pl-pds">'</span>DashboardController<span class="pl-pds">'</span></span>,
        [<span class="pl-s"><span class="pl-pds">'</span>$location<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>$routeParams<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>common<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>dataservice<span class="pl-pds">'</span></span>,
            <span class="pl-k">function</span> <span class="pl-en">Dashboard</span>(<span class="pl-smi">$location</span>, <span class="pl-smi">$routeParams</span>, <span class="pl-smi">common</span>, <span class="pl-smi">dataservice</span>) {}
        ]);</pre></div>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* avoid */</span>
angular
  .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app<span class="pl-pds">'</span></span>)
  .<span class="pl-en">controller</span>(<span class="pl-s"><span class="pl-pds">'</span>DashboardController<span class="pl-pds">'</span></span>,
      [<span class="pl-s"><span class="pl-pds">'</span>$location<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>$routeParams<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>common<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>dataservice<span class="pl-pds">'</span></span>, Dashboard]);

<span class="pl-k">function</span> <span class="pl-en">Dashboard</span>(<span class="pl-smi">$location</span>, <span class="pl-smi">$routeParams</span>, <span class="pl-smi">common</span>, <span class="pl-smi">dataservice</span>) {
}</pre></div>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* recommended */</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app<span class="pl-pds">'</span></span>)
    .<span class="pl-en">controller</span>(<span class="pl-s"><span class="pl-pds">'</span>DashboardController<span class="pl-pds">'</span></span>, DashboardController);

<span class="pl-smi">DashboardController</span>.<span class="pl-smi">$inject</span> <span class="pl-k">=</span> [<span class="pl-s"><span class="pl-pds">'</span>$location<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>$routeParams<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>common<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>dataservice<span class="pl-pds">'</span></span>];

<span class="pl-k">function</span> <span class="pl-en">DashboardController</span>(<span class="pl-smi">$location</span>, <span class="pl-smi">$routeParams</span>, <span class="pl-smi">common</span>, <span class="pl-smi">dataservice</span>) {
}</pre></div>

<p>Note: When your function is below a return statement the <code>$inject</code> may be unreachable (this may happen in a directive). You can solve this by moving the Controller outside of the directive.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* avoid */</span>
<span class="pl-c">// inside a directive definition</span>
<span class="pl-k">function</span> <span class="pl-en">outer</span>() {
    <span class="pl-k">var</span> ddo <span class="pl-k">=</span> {
        controller<span class="pl-k">:</span> DashboardPanelController,
        controllerAs<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>vm<span class="pl-pds">'</span></span>
    };
    <span class="pl-k">return</span> ddo;

    <span class="pl-smi">DashboardPanelController</span>.<span class="pl-smi">$inject</span> <span class="pl-k">=</span> [<span class="pl-s"><span class="pl-pds">'</span>logger<span class="pl-pds">'</span></span>]; <span class="pl-c">// Unreachable</span>
    <span class="pl-k">function</span> <span class="pl-en">DashboardPanelController</span>(<span class="pl-smi">logger</span>) {
    }
}</pre></div>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* recommended */</span>
<span class="pl-c">// outside a directive definition</span>
<span class="pl-k">function</span> <span class="pl-en">outer</span>() {
    <span class="pl-k">var</span> ddo <span class="pl-k">=</span> {
        controller<span class="pl-k">:</span> DashboardPanelController,
        controllerAs<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>vm<span class="pl-pds">'</span></span>
    };
    <span class="pl-k">return</span> ddo;
}

<span class="pl-smi">DashboardPanelController</span>.<span class="pl-smi">$inject</span> <span class="pl-k">=</span> [<span class="pl-s"><span class="pl-pds">'</span>logger<span class="pl-pds">'</span></span>];
<span class="pl-k">function</span> <span class="pl-en">DashboardPanelController</span>(<span class="pl-smi">logger</span>) {
}</pre></div></li>
</ul>

<h3><a id="user-content-manually-identify-route-resolver-dependencies" class="anchor" href="#manually-identify-route-resolver-dependencies" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Manually Identify Route Resolver Dependencies</h3>

<ul>
<li><p>Use <code>$inject</code> to manually identify your route resolver dependencies for Angular components.</p>

<p><em>Why?</em>: This technique breaks out the anonymous function for the route resolver, making it easier to read.</p>

<p><em>Why?</em>: An <code>$inject</code> statement can easily precede the resolver to handle making any dependencies minification safe.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* recommended */</span>
<span class="pl-k">function</span> <span class="pl-en">config</span>(<span class="pl-smi">$routeProvider</span>) {
    $routeProvider
        .<span class="pl-en">when</span>(<span class="pl-s"><span class="pl-pds">'</span>/avengers<span class="pl-pds">'</span></span>, {
            templateUrl<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>avengers.html<span class="pl-pds">'</span></span>,
            controller<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>AvengersController<span class="pl-pds">'</span></span>,
            controllerAs<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>vm<span class="pl-pds">'</span></span>,
            resolve<span class="pl-k">:</span> {
                moviesPrepService<span class="pl-k">:</span> moviesPrepService
            }
        });
}

<span class="pl-smi">moviesPrepService</span>.<span class="pl-smi">$inject</span> <span class="pl-k">=</span> [<span class="pl-s"><span class="pl-pds">'</span>movieService<span class="pl-pds">'</span></span>];
<span class="pl-k">function</span> <span class="pl-en">moviesPrepService</span>(<span class="pl-smi">movieService</span>) {
    <span class="pl-k">return</span> <span class="pl-smi">movieService</span>.<span class="pl-en">getMovies</span>();
}</pre></div></li>
</ul>