<h2><a id="user-content-controllers" class="anchor" href="#controllers" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Controllers</h2>

<h3><a id="user-content-controlleras-view-syntax" class="anchor" href="#controlleras-view-syntax" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>controllerAs View Syntax</h3>

<ul>
<li><p>Use the <a href="http://www.johnpapa.net/do-you-like-your-angular-controllers-with-or-without-sugar/"><code>controllerAs</code></a> syntax over the <code>classic controller with $scope</code> syntax.</p>

<p><em>Why?</em>: Controllers are constructed, "newed" up, and provide a single new instance, and the <code>controllerAs</code> syntax is closer to that of a JavaScript constructor than the <code>classic $scope syntax</code>.</p>

<p><em>Why?</em>: It promotes the use of binding to a "dotted" object in the View (e.g. <code>customer.name</code> instead of <code>name</code>), which is more contextual, easier to read, and avoids any reference issues that may occur without "dotting".</p>

<p><em>Why?</em>: Helps avoid using <code>$parent</code> calls in Views with nested controllers.</p>

<div class="highlight highlight-text-html-basic"><pre><span class="pl-c">&lt;!-- avoid --&gt;</span>
&lt;<span class="pl-ent">div</span> <span class="pl-e">ng-controller</span>=<span class="pl-s"><span class="pl-pds">"</span>CustomerController<span class="pl-pds">"</span></span>&gt;
    {{ name }}
&lt;/<span class="pl-ent">div</span>&gt;</pre></div>

<div class="highlight highlight-text-html-basic"><pre><span class="pl-c">&lt;!-- recommended --&gt;</span>
&lt;<span class="pl-ent">div</span> <span class="pl-e">ng-controller</span>=<span class="pl-s"><span class="pl-pds">"</span>CustomerController as customer<span class="pl-pds">"</span></span>&gt;
    {{ customer.name }}
&lt;/<span class="pl-ent">div</span>&gt;</pre></div></li>
</ul>
<h3><a id="user-content-controlleras-controller-syntax" class="anchor" href="#controlleras-controller-syntax" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>controllerAs Controller Syntax</h3>
<ul>
<li><p>Use the <code>controllerAs</code> syntax over the <code>classic controller with $scope</code> syntax.</p></li>
<li><p>The <code>controllerAs</code> syntax uses <code>this</code> inside controllers which gets bound to <code>$scope</code></p>

<p><em>Why?</em>: <code>controllerAs</code> is syntactic sugar over <code>$scope</code>. You can still bind to the View and still access <code>$scope</code> methods.</p>

<p><em>Why?</em>: Helps avoid the temptation of using <code>$scope</code> methods inside a controller when it may otherwise be better to avoid them or move the method to a factory, and reference them from the controller. Consider using <code>$scope</code> in a controller only when needed. For example when publishing and subscribing events using <a href="https://docs.angularjs.org/api/ng/type/$rootScope.Scope#$emit"><code>$emit</code></a>, <a href="https://docs.angularjs.org/api/ng/type/$rootScope.Scope#$broadcast"><code>$broadcast</code></a>, or <a href="https://docs.angularjs.org/api/ng/type/$rootScope.Scope#$on"><code>$on</code></a>.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* avoid */</span>
<span class="pl-k">function</span> <span class="pl-en">CustomerController</span>(<span class="pl-smi">$scope</span>) {
    <span class="pl-smi">$scope</span>.<span class="pl-c1">name</span> <span class="pl-k">=</span> {};
    <span class="pl-smi">$scope</span>.<span class="pl-en">sendMessage</span> <span class="pl-k">=</span> <span class="pl-k">function</span>() { };
}</pre></div>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* recommended - but see next section */</span>
<span class="pl-k">function</span> <span class="pl-en">CustomerController</span>() {
    <span class="pl-v">this</span>.<span class="pl-c1">name</span> <span class="pl-k">=</span> {};
    <span class="pl-v">this</span>.<span class="pl-en">sendMessage</span> <span class="pl-k">=</span> <span class="pl-k">function</span>() { };
}</pre></div></li>
</ul>