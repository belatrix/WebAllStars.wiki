<h2><a id="user-content-resolving-promises" class="anchor" href="#resolving-promises" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Resolving Promises</h2>

<h3><a id="user-content-controller-activation-promises" class="anchor" href="#controller-activation-promises" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Controller Activation Promises</h3>


<ul>
<li><p>Resolve start-up logic for a controller in an <code>activate</code> function.</p>

<p><em>Why?</em>: Placing start-up logic in a consistent place in the controller makes it easier to locate, more consistent to test, and helps avoid spreading out the activation logic across the controller.</p>

<p><em>Why?</em>: The controller <code>activate</code> makes it convenient to re-use the logic for a refresh for the controller/View, keeps the logic together, gets the user to the View faster, makes animations easy on the <code>ng-view</code> or <code>ui-view</code>, and feels snappier to the user.</p>

<p>Note: If you need to conditionally cancel the route before you start using the controller, use a <a href="#style-y081">route resolve</a> instead.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* avoid */</span>
<span class="pl-k">function</span> <span class="pl-en">AvengersController</span>(<span class="pl-smi">dataservice</span>) {
    <span class="pl-k">var</span> vm <span class="pl-k">=</span> <span class="pl-v">this</span>;
    <span class="pl-smi">vm</span>.<span class="pl-smi">avengers</span> <span class="pl-k">=</span> [];
    <span class="pl-smi">vm</span>.<span class="pl-c1">title</span> <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">'</span>Avengers<span class="pl-pds">'</span></span>;

    <span class="pl-smi">dataservice</span>.<span class="pl-en">getAvengers</span>().<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">data</span>) {
        <span class="pl-smi">vm</span>.<span class="pl-smi">avengers</span> <span class="pl-k">=</span> data;
        <span class="pl-k">return</span> <span class="pl-smi">vm</span>.<span class="pl-smi">avengers</span>;
    });
}</pre></div>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* recommended */</span>
<span class="pl-k">function</span> <span class="pl-en">AvengersController</span>(<span class="pl-smi">dataservice</span>) {
    <span class="pl-k">var</span> vm <span class="pl-k">=</span> <span class="pl-v">this</span>;
    <span class="pl-smi">vm</span>.<span class="pl-smi">avengers</span> <span class="pl-k">=</span> [];
    <span class="pl-smi">vm</span>.<span class="pl-c1">title</span> <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">'</span>Avengers<span class="pl-pds">'</span></span>;

    <span class="pl-en">activate</span>();

    <span class="pl-c">////////////</span>

    <span class="pl-k">function</span> <span class="pl-en">activate</span>() {
        <span class="pl-k">return</span> <span class="pl-smi">dataservice</span>.<span class="pl-en">getAvengers</span>().<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">data</span>) {
            <span class="pl-smi">vm</span>.<span class="pl-smi">avengers</span> <span class="pl-k">=</span> data;
            <span class="pl-k">return</span> <span class="pl-smi">vm</span>.<span class="pl-smi">avengers</span>;
        });
    }
}</pre></div></li>
</ul>

<ul>
<li><p>Resolve start-up logic for a controller in an <code>activate</code> function.</p>

<p><em>Why?</em>: Placing start-up logic in a consistent place in the controller makes it easier to locate, more consistent to test, and helps avoid spreading out the activation logic across the controller.</p>

<p><em>Why?</em>: The controller <code>activate</code> makes it convenient to re-use the logic for a refresh for the controller/View, keeps the logic together, gets the user to the View faster, makes animations easy on the <code>ng-view</code> or <code>ui-view</code>, and feels snappier to the user.</p>

<p>Note: If you need to conditionally cancel the route before you start using the controller, use a <a href="#style-y081">route resolve</a> instead.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* avoid */</span>
<span class="pl-k">function</span> <span class="pl-en">AvengersController</span>(<span class="pl-smi">dataservice</span>) {
    <span class="pl-k">var</span> vm <span class="pl-k">=</span> <span class="pl-v">this</span>;
    <span class="pl-smi">vm</span>.<span class="pl-smi">avengers</span> <span class="pl-k">=</span> [];
    <span class="pl-smi">vm</span>.<span class="pl-c1">title</span> <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">'</span>Avengers<span class="pl-pds">'</span></span>;

    <span class="pl-smi">dataservice</span>.<span class="pl-en">getAvengers</span>().<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">data</span>) {
        <span class="pl-smi">vm</span>.<span class="pl-smi">avengers</span> <span class="pl-k">=</span> data;
        <span class="pl-k">return</span> <span class="pl-smi">vm</span>.<span class="pl-smi">avengers</span>;
    });
}</pre></div>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* recommended */</span>
<span class="pl-k">function</span> <span class="pl-en">AvengersController</span>(<span class="pl-smi">dataservice</span>) {
    <span class="pl-k">var</span> vm <span class="pl-k">=</span> <span class="pl-v">this</span>;
    <span class="pl-smi">vm</span>.<span class="pl-smi">avengers</span> <span class="pl-k">=</span> [];
    <span class="pl-smi">vm</span>.<span class="pl-c1">title</span> <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">'</span>Avengers<span class="pl-pds">'</span></span>;

    <span class="pl-en">activate</span>();

    <span class="pl-c">////////////</span>

    <span class="pl-k">function</span> <span class="pl-en">activate</span>() {
        <span class="pl-k">return</span> <span class="pl-smi">dataservice</span>.<span class="pl-en">getAvengers</span>().<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">data</span>) {
            <span class="pl-smi">vm</span>.<span class="pl-smi">avengers</span> <span class="pl-k">=</span> data;
            <span class="pl-k">return</span> <span class="pl-smi">vm</span>.<span class="pl-smi">avengers</span>;
        });
    }
}</pre></div></li>
</ul>

<ul>
<li><p>When a controller depends on a promise to be resolved before the controller is activated, resolve those dependencies in the <code>$routeProvider</code> before the controller logic is executed. If you need to conditionally cancel a route before the controller is activated, use a route resolver.</p></li>
<li><p>Use a route resolve when you want to decide to cancel the route before ever transitioning to the View.</p>

<p><em>Why?</em>: A controller may require data before it loads. That data may come from a promise via a custom factory or <a href="https://docs.angularjs.org/api/ng/service/$http">$http</a>. Using a <a href="https://docs.angularjs.org/api/ngRoute/provider/$routeProvider">route resolve</a> allows the promise to resolve before the controller logic executes, so it might take action based on that data from the promise.</p>

<p><em>Why?</em>: The code executes after the route and in the controller’s activate function. The View starts to load right away. Data binding kicks in when the activate promise resolves. A “busy” animation can be shown during the view transition (via <code>ng-view</code> or <code>ui-view</code>)</p>

<p>Note: The code executes before the route via a promise. Rejecting the promise cancels the route. Resolve makes the new view wait for the route to resolve. A “busy” animation can be shown before the resolve and through the view transition. If you want to get to the View faster and do not require a checkpoint to decide if you can get to the View, consider the <a href="#style-y080">controller <code>activate</code> technique</a> instead.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* avoid */</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app<span class="pl-pds">'</span></span>)
    .<span class="pl-en">controller</span>(<span class="pl-s"><span class="pl-pds">'</span>AvengersController<span class="pl-pds">'</span></span>, AvengersController);

<span class="pl-k">function</span> <span class="pl-en">AvengersController</span>(<span class="pl-smi">movieService</span>) {
    <span class="pl-k">var</span> vm <span class="pl-k">=</span> <span class="pl-v">this</span>;
    <span class="pl-c">// unresolved</span>
    <span class="pl-smi">vm</span>.<span class="pl-smi">movies</span>;
    <span class="pl-c">// resolved asynchronously</span>
    <span class="pl-smi">movieService</span>.<span class="pl-en">getMovies</span>().<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">response</span>) {
        <span class="pl-smi">vm</span>.<span class="pl-smi">movies</span> <span class="pl-k">=</span> <span class="pl-smi">response</span>.<span class="pl-smi">movies</span>;
    });
}</pre></div>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* better */</span>

<span class="pl-c">// route-config.js</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app<span class="pl-pds">'</span></span>)
    .<span class="pl-en">config</span>(config);

<span class="pl-k">function</span> <span class="pl-en">config</span>(<span class="pl-smi">$routeProvider</span>) {
    $routeProvider
        .<span class="pl-en">when</span>(<span class="pl-s"><span class="pl-pds">'</span>/avengers<span class="pl-pds">'</span></span>, {
            templateUrl<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>avengers.html<span class="pl-pds">'</span></span>,
            controller<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>AvengersController<span class="pl-pds">'</span></span>,
            controllerAs<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>vm<span class="pl-pds">'</span></span>,
            resolve<span class="pl-k">:</span> {
                <span class="pl-en">moviesPrepService</span><span class="pl-k">:</span> <span class="pl-k">function</span>(<span class="pl-smi">movieService</span>) {
                    <span class="pl-k">return</span> <span class="pl-smi">movieService</span>.<span class="pl-en">getMovies</span>();
                }
            }
        });
}

<span class="pl-c">// avengers.js</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app<span class="pl-pds">'</span></span>)
    .<span class="pl-en">controller</span>(<span class="pl-s"><span class="pl-pds">'</span>AvengersController<span class="pl-pds">'</span></span>, AvengersController);

<span class="pl-smi">AvengersController</span>.<span class="pl-smi">$inject</span> <span class="pl-k">=</span> [<span class="pl-s"><span class="pl-pds">'</span>moviesPrepService<span class="pl-pds">'</span></span>];
<span class="pl-k">function</span> <span class="pl-en">AvengersController</span>(<span class="pl-smi">moviesPrepService</span>) {
    <span class="pl-k">var</span> vm <span class="pl-k">=</span> <span class="pl-v">this</span>;
    <span class="pl-smi">vm</span>.<span class="pl-smi">movies</span> <span class="pl-k">=</span> <span class="pl-smi">moviesPrepService</span>.<span class="pl-smi">movies</span>;
}</pre></div>

<p>Note: The example below shows the route resolve points to a named function, which is easier to debug and easier to handle dependency injection.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* even better */</span>

<span class="pl-c">// route-config.js</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app<span class="pl-pds">'</span></span>)
    .<span class="pl-en">config</span>(config);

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

<span class="pl-k">function</span> <span class="pl-en">moviesPrepService</span>(<span class="pl-smi">movieService</span>) {
    <span class="pl-k">return</span> <span class="pl-smi">movieService</span>.<span class="pl-en">getMovies</span>();
}

<span class="pl-c">// avengers.js</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app<span class="pl-pds">'</span></span>)
    .<span class="pl-en">controller</span>(<span class="pl-s"><span class="pl-pds">'</span>AvengersController<span class="pl-pds">'</span></span>, AvengersController);

<span class="pl-smi">AvengersController</span>.<span class="pl-smi">$inject</span> <span class="pl-k">=</span> [<span class="pl-s"><span class="pl-pds">'</span>moviesPrepService<span class="pl-pds">'</span></span>];
<span class="pl-k">function</span> <span class="pl-en">AvengersController</span>(<span class="pl-smi">moviesPrepService</span>) {
      <span class="pl-k">var</span> vm <span class="pl-k">=</span> <span class="pl-v">this</span>;
      <span class="pl-smi">vm</span>.<span class="pl-smi">movies</span> <span class="pl-k">=</span> <span class="pl-smi">moviesPrepService</span>.<span class="pl-smi">movies</span>;
}</pre></div>

<p>Note: The code example's dependency on <code>movieService</code> is not minification safe on its own. For details on how to make this code minification safe, see the sections on <a href="#manual-annotating-for-dependency-injection">dependency injection</a> and on <a href="#minification-and-annotation">minification and annotation</a>.</p></li>
</ul>

<h3><a id="user-content-handling-exceptions-with-promises" class="anchor" href="#handling-exceptions-with-promises" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Handling Exceptions with Promises</h3>

<ul>
<li><p>The <code>catch</code> block of a promise must return a rejected promise to maintain the exception in the promise chain.</p></li>
<li><p>Always handle exceptions in services/factories.</p>

<p><em>Why?</em>: If the <code>catch</code> block does not return a rejected promise, the caller of the promise will not know an exception occurred. The caller's <code>then</code> will execute. Thus, the user may never know what happened.</p>

<p><em>Why?</em>: To avoid swallowing errors and misinforming the user.</p>

<p>Note: Consider putting any exception handling in a function in a shared module and service.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* avoid */</span>

<span class="pl-k">function</span> <span class="pl-en">getCustomer</span>(<span class="pl-smi">id</span>) {
    <span class="pl-k">return</span> <span class="pl-smi">$http</span>.<span class="pl-c1">get</span>(<span class="pl-s"><span class="pl-pds">'</span>/api/customer/<span class="pl-pds">'</span></span> <span class="pl-k">+</span> id)
        .<span class="pl-en">then</span>(getCustomerComplete)
        .<span class="pl-en">catch</span>(getCustomerFailed);

    <span class="pl-k">function</span> <span class="pl-en">getCustomerComplete</span>(<span class="pl-smi">data</span>, <span class="pl-smi">status</span>, <span class="pl-smi">headers</span>, <span class="pl-smi">config</span>) {
        <span class="pl-k">return</span> <span class="pl-smi">data</span>.<span class="pl-c1">data</span>;
    }

    <span class="pl-k">function</span> <span class="pl-en">getCustomerFailed</span>(<span class="pl-smi">e</span>) {
        <span class="pl-k">var</span> newMessage <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">'</span>XHR Failed for getCustomer<span class="pl-pds">'</span></span>
        <span class="pl-k">if</span> (<span class="pl-smi">e</span>.<span class="pl-c1">data</span> <span class="pl-k">&amp;&amp;</span> <span class="pl-smi">e</span>.<span class="pl-c1">data</span>.<span class="pl-c1">description</span>) {
          newMessage <span class="pl-k">=</span> newMessage <span class="pl-k">+</span> <span class="pl-s"><span class="pl-pds">'</span><span class="pl-cce">\n</span><span class="pl-pds">'</span></span> <span class="pl-k">+</span> <span class="pl-smi">e</span>.<span class="pl-c1">data</span>.<span class="pl-c1">description</span>;
        }
        <span class="pl-smi">e</span>.<span class="pl-c1">data</span>.<span class="pl-c1">description</span> <span class="pl-k">=</span> newMessage;
        <span class="pl-smi">logger</span>.<span class="pl-en">error</span>(newMessage);
        <span class="pl-c">// ***</span>
        <span class="pl-c">// Notice there is no return of the rejected promise</span>
        <span class="pl-c">// ***</span>
    }
}

<span class="pl-c">/* recommended */</span>
<span class="pl-k">function</span> <span class="pl-en">getCustomer</span>(<span class="pl-smi">id</span>) {
    <span class="pl-k">return</span> <span class="pl-smi">$http</span>.<span class="pl-c1">get</span>(<span class="pl-s"><span class="pl-pds">'</span>/api/customer/<span class="pl-pds">'</span></span> <span class="pl-k">+</span> id)
        .<span class="pl-en">then</span>(getCustomerComplete)
        .<span class="pl-en">catch</span>(getCustomerFailed);

    <span class="pl-k">function</span> <span class="pl-en">getCustomerComplete</span>(<span class="pl-smi">data</span>, <span class="pl-smi">status</span>, <span class="pl-smi">headers</span>, <span class="pl-smi">config</span>) {
        <span class="pl-k">return</span> <span class="pl-smi">data</span>.<span class="pl-c1">data</span>;
    }

    <span class="pl-k">function</span> <span class="pl-en">getCustomerFailed</span>(<span class="pl-smi">e</span>) {
        <span class="pl-k">var</span> newMessage <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">'</span>XHR Failed for getCustomer<span class="pl-pds">'</span></span>
        <span class="pl-k">if</span> (<span class="pl-smi">e</span>.<span class="pl-c1">data</span> <span class="pl-k">&amp;&amp;</span> <span class="pl-smi">e</span>.<span class="pl-c1">data</span>.<span class="pl-c1">description</span>) {
          newMessage <span class="pl-k">=</span> newMessage <span class="pl-k">+</span> <span class="pl-s"><span class="pl-pds">'</span><span class="pl-cce">\n</span><span class="pl-pds">'</span></span> <span class="pl-k">+</span> <span class="pl-smi">e</span>.<span class="pl-c1">data</span>.<span class="pl-c1">description</span>;
        }
        <span class="pl-smi">e</span>.<span class="pl-c1">data</span>.<span class="pl-c1">description</span> <span class="pl-k">=</span> newMessage;
        <span class="pl-smi">logger</span>.<span class="pl-en">error</span>(newMessage);
        <span class="pl-k">return</span> <span class="pl-smi">$q</span>.<span class="pl-en">reject</span>(e);
    }
}</pre></div></li>
</ul>