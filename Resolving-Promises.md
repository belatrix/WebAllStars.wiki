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