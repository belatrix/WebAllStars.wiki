<h2><a id="user-content-directives" class="anchor" href="#directives" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Directives</h2>
<h3><a id="user-content-limit-1-per-file" class="anchor" href="#limit-1-per-file" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Limit 1 Per File</h3>
<ul>
<li><p>Create one directive per file. Name the file for the directive.</p>

<p><em>Why?</em>: It is easy to mash all the directives in one file, but difficult to then break those out so some are shared across apps, some across modules, some just for one module.</p>

<p><em>Why?</em>: One directive per file is easy to maintain.</p>

<blockquote>
<p>Note: "<strong>Best Practice</strong>: Directives should clean up after themselves. You can use <code>element.on('$destroy', ...)</code> or <code>scope.$on('$destroy', ...)</code> to run a clean-up function when the directive is removed" ... from the Angular documentation.</p>
</blockquote>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* avoid */</span>
<span class="pl-c">/* directives.js */</span>

angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app.widgets<span class="pl-pds">'</span></span>)

    <span class="pl-c">/* order directive that is specific to the order module */</span>
    .<span class="pl-en">directive</span>(<span class="pl-s"><span class="pl-pds">'</span>orderCalendarRange<span class="pl-pds">'</span></span>, orderCalendarRange)

    <span class="pl-c">/* sales directive that can be used anywhere across the sales app */</span>
    .<span class="pl-en">directive</span>(<span class="pl-s"><span class="pl-pds">'</span>salesCustomerInfo<span class="pl-pds">'</span></span>, salesCustomerInfo)

    <span class="pl-c">/* spinner directive that can be used anywhere across apps */</span>
    .<span class="pl-en">directive</span>(<span class="pl-s"><span class="pl-pds">'</span>sharedSpinner<span class="pl-pds">'</span></span>, sharedSpinner);

<span class="pl-k">function</span> <span class="pl-en">orderCalendarRange</span>() {
    <span class="pl-c">/* implementation details */</span>
}

<span class="pl-k">function</span> <span class="pl-en">salesCustomerInfo</span>() {
    <span class="pl-c">/* implementation details */</span>
}

<span class="pl-k">function</span> <span class="pl-en">sharedSpinner</span>() {
    <span class="pl-c">/* implementation details */</span>
}</pre></div>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* recommended */</span>
<span class="pl-c">/* calendar-range.directive.js */</span>

<span class="pl-c">/**</span>
<span class="pl-c">* <span class="pl-k">@desc</span> order directive that is specific to the order module at a company named Acme</span>
<span class="pl-c">* <span class="pl-k">@example</span> &lt;div acme-order-calendar-range&gt;&lt;/div&gt;</span>
<span class="pl-c">*/</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>sales.order<span class="pl-pds">'</span></span>)
    .<span class="pl-en">directive</span>(<span class="pl-s"><span class="pl-pds">'</span>acmeOrderCalendarRange<span class="pl-pds">'</span></span>, orderCalendarRange);

<span class="pl-k">function</span> <span class="pl-en">orderCalendarRange</span>() {
    <span class="pl-c">/* implementation details */</span>
}</pre></div>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* recommended */</span>
<span class="pl-c">/* customer-info.directive.js */</span>

<span class="pl-c">/**</span>
<span class="pl-c">* <span class="pl-k">@desc</span> sales directive that can be used anywhere across the sales app at a company named Acme</span>
<span class="pl-c">* <span class="pl-k">@example</span> &lt;div acme-sales-customer-info&gt;&lt;/div&gt;</span>
<span class="pl-c">*/</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>sales.widgets<span class="pl-pds">'</span></span>)
    .<span class="pl-en">directive</span>(<span class="pl-s"><span class="pl-pds">'</span>acmeSalesCustomerInfo<span class="pl-pds">'</span></span>, salesCustomerInfo);

<span class="pl-k">function</span> <span class="pl-en">salesCustomerInfo</span>() {
    <span class="pl-c">/* implementation details */</span>
}</pre></div>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* recommended */</span>
<span class="pl-c">/* spinner.directive.js */</span>

<span class="pl-c">/**</span>
<span class="pl-c">* <span class="pl-k">@desc</span> spinner directive that can be used anywhere across apps at a company named Acme</span>
<span class="pl-c">* <span class="pl-k">@example</span> &lt;div acme-shared-spinner&gt;&lt;/div&gt;</span>
<span class="pl-c">*/</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>shared.widgets<span class="pl-pds">'</span></span>)
    .<span class="pl-en">directive</span>(<span class="pl-s"><span class="pl-pds">'</span>acmeSharedSpinner<span class="pl-pds">'</span></span>, sharedSpinner);

<span class="pl-k">function</span> <span class="pl-en">sharedSpinner</span>() {
    <span class="pl-c">/* implementation details */</span>
}</pre></div>

<p>Note: There are many naming options for directives, especially since they can be used in narrow or wide scopes. Choose one that makes the directive and its file name distinct and clear. Some examples are below, but see the <a href="#naming">Naming</a> section for more recommendations.</p></li>
</ul>

<h3><a id="user-content-manipulate-dom-in-a-directive" class="anchor" href="#manipulate-dom-in-a-directive" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Manipulate DOM in a Directive</h3>

<ul>
<li><p>When manipulating the DOM directly, use a directive. If alternative ways can be used such as using CSS to set styles or the <a href="https://docs.angularjs.org/api/ngAnimate">animation services</a>, Angular templating, <a href="https://docs.angularjs.org/api/ng/directive/ngShow"><code>ngShow</code></a> or <a href="https://docs.angularjs.org/api/ng/directive/ngHide"><code>ngHide</code></a>, then use those instead. For example, if the directive simply hides and shows, use ngHide/ngShow.</p>

<p><em>Why?</em>: DOM manipulation can be difficult to test, debug, and there are often better ways (e.g. CSS, animations, templates)</p></li>
</ul>

<h3><a id="user-content-provide-a-unique-directive-prefix" class="anchor" href="#provide-a-unique-directive-prefix" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Provide a Unique Directive Prefix</h3>

<ul>
<li><p>Provide a short, unique and descriptive directive prefix such as <code>acmeSalesCustomerInfo</code> which would be declared in HTML as <code>acme-sales-customer-info</code>.</p>

<p><em>Why?</em>: The unique short prefix identifies the directive's context and origin. For example a prefix of <code>cc-</code> may indicate that the directive is part of a CodeCamper app while <code>acme-</code> may indicate a directive for the Acme company.</p>

<p>Note: Avoid <code>ng-</code> as these are reserved for Angular directives. Research widely used directives to avoid naming conflicts, such as <code>ion-</code> for the <a href="http://ionicframework.com/">Ionic Framework</a>.</p></li>
</ul>

<h3><a id="user-content-restrict-to-elements-and-attributes" class="anchor" href="#restrict-to-elements-and-attributes" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Restrict to Elements and Attributes</h3>

<ul>
<li><p>When creating a directive that makes sense as a stand-alone element, allow restrict <code>E</code> (custom element) and optionally restrict <code>A</code> (custom attribute). Generally, if it could be its own control, <code>E</code> is appropriate. General guideline is allow <code>EA</code> but lean towards implementing as an element when it's stand-alone and as an attribute when it enhances its existing DOM element.</p>

<p><em>Why?</em>: It makes sense.</p>

<p><em>Why?</em>: While we can allow the directive to be used as a class, if the directive is truly acting as an element it makes more sense as an element or at least as an attribute.</p>

<p>Note: EA is the default for Angular 1.3 +</p>

<div class="highlight highlight-text-html-basic"><pre><span class="pl-c">&lt;!-- avoid --&gt;</span>
&lt;<span class="pl-ent">div</span> <span class="pl-e">class</span>=<span class="pl-s"><span class="pl-pds">"</span>my-calendar-range<span class="pl-pds">"</span></span>&gt;&lt;/<span class="pl-ent">div</span>&gt;</pre></div>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* avoid */</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app.widgets<span class="pl-pds">'</span></span>)
    .<span class="pl-en">directive</span>(<span class="pl-s"><span class="pl-pds">'</span>myCalendarRange<span class="pl-pds">'</span></span>, myCalendarRange);

<span class="pl-k">function</span> <span class="pl-en">myCalendarRange</span>() {
    <span class="pl-k">var</span> directive <span class="pl-k">=</span> {
        link<span class="pl-k">:</span> link,
        templateUrl<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>/template/is/located/here.html<span class="pl-pds">'</span></span>,
        restrict<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>C<span class="pl-pds">'</span></span>
    };
    <span class="pl-k">return</span> directive;

    <span class="pl-k">function</span> <span class="pl-en">link</span>(<span class="pl-smi">scope</span>, <span class="pl-smi">element</span>, <span class="pl-smi">attrs</span>) {
      <span class="pl-c">/* */</span>
    }
}</pre></div>

<div class="highlight highlight-text-html-basic"><pre><span class="pl-c">&lt;!-- recommended --&gt;</span>
&lt;<span class="pl-ent">my</span><span class="pl-e">-calendar-range</span>&gt;&lt;/<span class="pl-ent">my</span><span class="pl-e">-calendar-range</span>&gt;
&lt;<span class="pl-ent">div</span> <span class="pl-e">my-calendar-range</span>&gt;&lt;/<span class="pl-ent">div</span>&gt;</pre></div>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* recommended */</span>
angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app.widgets<span class="pl-pds">'</span></span>)
    .<span class="pl-en">directive</span>(<span class="pl-s"><span class="pl-pds">'</span>myCalendarRange<span class="pl-pds">'</span></span>, myCalendarRange);

<span class="pl-k">function</span> <span class="pl-en">myCalendarRange</span>() {
    <span class="pl-k">var</span> directive <span class="pl-k">=</span> {
        link<span class="pl-k">:</span> link,
        templateUrl<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>/template/is/located/here.html<span class="pl-pds">'</span></span>,
        restrict<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>EA<span class="pl-pds">'</span></span>
    };
    <span class="pl-k">return</span> directive;

    <span class="pl-k">function</span> <span class="pl-en">link</span>(<span class="pl-smi">scope</span>, <span class="pl-smi">element</span>, <span class="pl-smi">attrs</span>) {
      <span class="pl-c">/* */</span>
    }
}</pre></div></li>
</ul>

<h3><a id="user-content-directives-and-controlleras" class="anchor" href="#directives-and-controlleras" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Directives and ControllerAs</h3>

<ul>
<li><p>Use <code>controller as</code> syntax with a directive to be consistent with using <code>controller as</code> with view and controller pairings.</p>

<p><em>Why?</em>: It makes sense and it's not difficult.</p>

<p>Note: The directive below demonstrates some of the ways you can use scope inside of link and directive controllers, using controllerAs. I in-lined the template just to keep it all in one place.</p>

<p>Note: Regarding dependency injection, see <a href="#manual-annotating-for-dependency-injection">Manually Identify Dependencies</a>.</p>

<p>Note: Note that the directive's controller is outside the directive's closure. This style eliminates issues where the injection gets created as unreachable code after a <code>return</code>.</p>

<div class="highlight highlight-text-html-basic"><pre>&lt;<span class="pl-ent">div</span> <span class="pl-e">my-example</span> <span class="pl-e">max</span>=<span class="pl-s"><span class="pl-pds">"</span>77<span class="pl-pds">"</span></span>&gt;&lt;/<span class="pl-ent">div</span>&gt;</pre></div>

<div class="highlight highlight-source-js"><pre>angular
    .<span class="pl-en">module</span>(<span class="pl-s"><span class="pl-pds">'</span>app<span class="pl-pds">'</span></span>)
    .<span class="pl-en">directive</span>(<span class="pl-s"><span class="pl-pds">'</span>myExample<span class="pl-pds">'</span></span>, myExample);

<span class="pl-k">function</span> <span class="pl-en">myExample</span>() {
    <span class="pl-k">var</span> directive <span class="pl-k">=</span> {
        restrict<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>EA<span class="pl-pds">'</span></span>,
        templateUrl<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>app/feature/example.directive.html<span class="pl-pds">'</span></span>,
        scope<span class="pl-k">:</span> {
            max<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>=<span class="pl-pds">'</span></span>
        },
        link<span class="pl-k">:</span> linkFunc,
        controller<span class="pl-k">:</span> ExampleController,
        <span class="pl-c">// note: This would be 'ExampleController' (the exported controller name, as string)</span>
        <span class="pl-c">// if referring to a defined controller in its separate file.</span>
        controllerAs<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>vm<span class="pl-pds">'</span></span>,
        bindToController<span class="pl-k">:</span> <span class="pl-c1">true</span> <span class="pl-c">// because the scope is isolated</span>
    };

    <span class="pl-k">return</span> directive;

    <span class="pl-k">function</span> <span class="pl-en">linkFunc</span>(<span class="pl-smi">scope</span>, <span class="pl-smi">el</span>, <span class="pl-smi">attr</span>, <span class="pl-smi">ctrl</span>) {
        <span class="pl-en">console</span>.<span class="pl-c1">log</span>(<span class="pl-s"><span class="pl-pds">'</span>LINK: scope.min = %s *** should be undefined<span class="pl-pds">'</span></span>, <span class="pl-smi">scope</span>.<span class="pl-smi">min</span>);
        <span class="pl-en">console</span>.<span class="pl-c1">log</span>(<span class="pl-s"><span class="pl-pds">'</span>LINK: scope.max = %s *** should be undefined<span class="pl-pds">'</span></span>, <span class="pl-smi">scope</span>.<span class="pl-smi">max</span>);
        <span class="pl-en">console</span>.<span class="pl-c1">log</span>(<span class="pl-s"><span class="pl-pds">'</span>LINK: scope.vm.min = %s<span class="pl-pds">'</span></span>, <span class="pl-smi">scope</span>.<span class="pl-smi">vm</span>.<span class="pl-smi">min</span>);
        <span class="pl-en">console</span>.<span class="pl-c1">log</span>(<span class="pl-s"><span class="pl-pds">'</span>LINK: scope.vm.max = %s<span class="pl-pds">'</span></span>, <span class="pl-smi">scope</span>.<span class="pl-smi">vm</span>.<span class="pl-smi">max</span>);
    }
}

<span class="pl-smi">ExampleController</span>.<span class="pl-smi">$inject</span> <span class="pl-k">=</span> [<span class="pl-s"><span class="pl-pds">'</span>$scope<span class="pl-pds">'</span></span>];

<span class="pl-k">function</span> <span class="pl-en">ExampleController</span>(<span class="pl-smi">$scope</span>) {
    <span class="pl-c">// Injecting $scope just for comparison</span>
    <span class="pl-k">var</span> vm <span class="pl-k">=</span> <span class="pl-v">this</span>;

    <span class="pl-smi">vm</span>.<span class="pl-smi">min</span> <span class="pl-k">=</span> <span class="pl-c1">3</span>;

    <span class="pl-en">console</span>.<span class="pl-c1">log</span>(<span class="pl-s"><span class="pl-pds">'</span>CTRL: $scope.vm.min = %s<span class="pl-pds">'</span></span>, <span class="pl-smi">$scope</span>.<span class="pl-smi">vm</span>.<span class="pl-smi">min</span>);
    <span class="pl-en">console</span>.<span class="pl-c1">log</span>(<span class="pl-s"><span class="pl-pds">'</span>CTRL: $scope.vm.max = %s<span class="pl-pds">'</span></span>, <span class="pl-smi">$scope</span>.<span class="pl-smi">vm</span>.<span class="pl-smi">max</span>);
    <span class="pl-en">console</span>.<span class="pl-c1">log</span>(<span class="pl-s"><span class="pl-pds">'</span>CTRL: vm.min = %s<span class="pl-pds">'</span></span>, <span class="pl-smi">vm</span>.<span class="pl-smi">min</span>);
    <span class="pl-en">console</span>.<span class="pl-c1">log</span>(<span class="pl-s"><span class="pl-pds">'</span>CTRL: vm.max = %s<span class="pl-pds">'</span></span>, <span class="pl-smi">vm</span>.<span class="pl-smi">max</span>);
}</pre></div>

<div class="highlight highlight-text-html-basic"><pre><span class="pl-c">&lt;!-- example.directive.html --&gt;</span>
&lt;<span class="pl-ent">div</span>&gt;hello world&lt;/<span class="pl-ent">div</span>&gt;
&lt;<span class="pl-ent">div</span>&gt;max={{vm.max}}&lt;<span class="pl-ent">input</span> <span class="pl-e">ng-model</span>=<span class="pl-s"><span class="pl-pds">"</span>vm.max<span class="pl-pds">"</span></span>/&gt;&lt;/<span class="pl-ent">div</span>&gt;
&lt;<span class="pl-ent">div</span>&gt;min={{vm.min}}&lt;<span class="pl-ent">input</span> <span class="pl-e">ng-model</span>=<span class="pl-s"><span class="pl-pds">"</span>vm.min<span class="pl-pds">"</span></span>/&gt;&lt;/<span class="pl-ent">div</span>&gt;</pre></div>

<p>Note: You can also name the controller when you inject it into the link function and access directive attributes as properties of the controller.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">// Alternative to above example</span>
<span class="pl-k">function</span> <span class="pl-en">linkFunc</span>(<span class="pl-smi">scope</span>, <span class="pl-smi">el</span>, <span class="pl-smi">attr</span>, <span class="pl-smi">vm</span>) {
    <span class="pl-en">console</span>.<span class="pl-c1">log</span>(<span class="pl-s"><span class="pl-pds">'</span>LINK: scope.min = %s *** should be undefined<span class="pl-pds">'</span></span>, <span class="pl-smi">scope</span>.<span class="pl-smi">min</span>);
    <span class="pl-en">console</span>.<span class="pl-c1">log</span>(<span class="pl-s"><span class="pl-pds">'</span>LINK: scope.max = %s *** should be undefined<span class="pl-pds">'</span></span>, <span class="pl-smi">scope</span>.<span class="pl-smi">max</span>);
    <span class="pl-en">console</span>.<span class="pl-c1">log</span>(<span class="pl-s"><span class="pl-pds">'</span>LINK: vm.min = %s<span class="pl-pds">'</span></span>, <span class="pl-smi">vm</span>.<span class="pl-smi">min</span>);
    <span class="pl-en">console</span>.<span class="pl-c1">log</span>(<span class="pl-s"><span class="pl-pds">'</span>LINK: vm.max = %s<span class="pl-pds">'</span></span>, <span class="pl-smi">vm</span>.<span class="pl-smi">max</span>);
}</pre></div></li>
</ul>