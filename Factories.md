<h2><a id="user-content-factories" class="anchor" href="#factories" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Factories</h2>

<h3><a id="user-content-single-responsibility-1" class="anchor" href="#single-responsibility-1" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Single Responsibility</h3>

<ul>
<li>Factories should have a <a href="https://en.wikipedia.org/wiki/Single_responsibility_principle">single responsibility</a>, that is encapsulated by its context. Once a factory begins to exceed that singular purpose, a new factory should be created.</li>
</ul>

<h3><a id="user-content-singletons-1" class="anchor" href="#singletons-1" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Singletons</h3>

<ul>
<li><p>Factories are singletons and return an object that contains the members of the service.</p>

<p>Note: <a href="https://docs.angularjs.org/guide/services">All Angular services are singletons</a>.</p></li>
</ul>

<h3><a id="user-content-accessible-members-up-top" class="anchor" href="#accessible-members-up-top" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Accessible Members Up Top</h3>

<ul>
<li><p>Expose the callable members of the service (its interface) at the top, using a technique derived from the <a href="https://addyosmani.com/resources/essentialjsdesignpatterns/book/#revealingmodulepatternjavascript">Revealing Module Pattern</a>.</p>

<p><em>Why?</em>: Placing the callable members at the top makes it easy to read and helps you instantly identify which members of the service can be called and must be unit tested (and/or mocked).</p>

<p><em>Why?</em>: This is especially helpful when the file gets longer as it helps avoid the need to scroll to see what is exposed.</p>

<p><em>Why?</em>: Setting functions as you go can be easy, but when those functions are more than 1 line of code they can reduce the readability and cause more scrolling. Defining the callable interface via the returned service moves the implementation details down, keeps the callable interface up top, and makes it easier to read.</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* avoid */</span>
<span class="pl-k">function</span> <span class="pl-en">dataService</span>() {
  <span class="pl-k">var</span> someValue <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">'</span><span class="pl-pds">'</span></span>;
  <span class="pl-k">function</span> <span class="pl-en">save</span>() {
    <span class="pl-c">/* */</span>
  };
  <span class="pl-k">function</span> <span class="pl-en">validate</span>() {
    <span class="pl-c">/* */</span>
  };

  <span class="pl-k">return</span> {
      save<span class="pl-k">:</span> save,
      someValue<span class="pl-k">:</span> someValue,
      validate<span class="pl-k">:</span> validate
  };
}</pre></div>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/* recommended */</span>
<span class="pl-k">function</span> <span class="pl-en">dataService</span>() {
    <span class="pl-k">var</span> someValue <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">'</span><span class="pl-pds">'</span></span>;
    <span class="pl-k">var</span> service <span class="pl-k">=</span> {
        save<span class="pl-k">:</span> save,
        someValue<span class="pl-k">:</span> someValue,
        validate<span class="pl-k">:</span> validate
    };
    <span class="pl-k">return</span> service;

    <span class="pl-c">////////////</span>

    <span class="pl-k">function</span> <span class="pl-en">save</span>() {
        <span class="pl-c">/* */</span>
    };

    <span class="pl-k">function</span> <span class="pl-en">validate</span>() {
        <span class="pl-c">/* */</span>
    };
}</pre></div>

<p>This way bindings are mirrored across the host object, primitive values cannot update alone using the revealing module pattern.</p>

<p><a href="https://raw.githubusercontent.com/johnpapa/angular-styleguide/master/a1/assets/above-the-fold-2.png" target="_blank"><img src="https://raw.githubusercontent.com/johnpapa/angular-styleguide/master/a1/assets/above-the-fold-2.png" alt="Factories Using &quot;Above the Fold&quot;" style="max-width:100%;"></a></p></li>
</ul>

<h3><a id="user-content-function-declarations-to-hide-implementation-details-1" class="anchor" href="#function-declarations-to-hide-implementation-details-1" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Function Declarations to Hide Implementation Details</h3>

<ul>
<li><p>Use function declarations to hide implementation details. Keep your accessible members of the factory up top. Point those to function declarations that appears later in the file. For more details see <a href="http://www.johnpapa.net/angular-function-declarations-function-expressions-and-readable-code">this post</a>.</p>

<p><em>Why?</em>: Placing accessible members at the top makes it easy to read and helps you instantly identify which functions of the factory you can access externally.</p>

<p><em>Why?</em>: Placing the implementation details of a function later in the file moves that complexity out of view so you can see the important stuff up top.</p>

<p><em>Why?</em>: Function declarations are hoisted so there are no concerns over using a function before it is defined (as there would be with function expressions).</p>

<p><em>Why?</em>: You never have to worry with function declarations that moving <code>var a</code> before <code>var b</code> will break your code because <code>a</code> depends on <code>b</code>.</p>

<p><em>Why?</em>: Order is critical with function expressions</p>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/**</span>
<span class="pl-c">* avoid</span>
<span class="pl-c">* Using function expressions</span>
<span class="pl-c">*/</span>
<span class="pl-k">function</span> <span class="pl-en">dataservice</span>(<span class="pl-smi">$http</span>, <span class="pl-smi">$location</span>, <span class="pl-smi">$q</span>, <span class="pl-smi">exception</span>, <span class="pl-smi">logger</span>) {
  <span class="pl-k">var</span> isPrimed <span class="pl-k">=</span> <span class="pl-c1">false</span>;
  <span class="pl-k">var</span> primePromise;

  <span class="pl-k">var</span> <span class="pl-en">getAvengers</span> <span class="pl-k">=</span> <span class="pl-k">function</span>() {
      <span class="pl-c">// implementation details go here</span>
  };

  <span class="pl-k">var</span> <span class="pl-en">getAvengerCount</span> <span class="pl-k">=</span> <span class="pl-k">function</span>() {
      <span class="pl-c">// implementation details go here</span>
  };

  <span class="pl-k">var</span> <span class="pl-en">getAvengersCast</span> <span class="pl-k">=</span> <span class="pl-k">function</span>() {
     <span class="pl-c">// implementation details go here</span>
  };

  <span class="pl-k">var</span> <span class="pl-en">prime</span> <span class="pl-k">=</span> <span class="pl-k">function</span>() {
     <span class="pl-c">// implementation details go here</span>
  };

  <span class="pl-k">var</span> <span class="pl-en">ready</span> <span class="pl-k">=</span> <span class="pl-k">function</span>(<span class="pl-smi">nextPromises</span>) {
      <span class="pl-c">// implementation details go here</span>
  };

  <span class="pl-k">var</span> service <span class="pl-k">=</span> {
      getAvengersCast<span class="pl-k">:</span> getAvengersCast,
      getAvengerCount<span class="pl-k">:</span> getAvengerCount,
      getAvengers<span class="pl-k">:</span> getAvengers,
      ready<span class="pl-k">:</span> ready
  };

  <span class="pl-k">return</span> service;
}</pre></div>

<div class="highlight highlight-source-js"><pre><span class="pl-c">/**</span>
<span class="pl-c">* recommended</span>
<span class="pl-c">* Using function declarations</span>
<span class="pl-c">* and accessible members up top.</span>
<span class="pl-c">*/</span>
<span class="pl-k">function</span> <span class="pl-en">dataservice</span>(<span class="pl-smi">$http</span>, <span class="pl-smi">$location</span>, <span class="pl-smi">$q</span>, <span class="pl-smi">exception</span>, <span class="pl-smi">logger</span>) {
    <span class="pl-k">var</span> isPrimed <span class="pl-k">=</span> <span class="pl-c1">false</span>;
    <span class="pl-k">var</span> primePromise;

    <span class="pl-k">var</span> service <span class="pl-k">=</span> {
        getAvengersCast<span class="pl-k">:</span> getAvengersCast,
        getAvengerCount<span class="pl-k">:</span> getAvengerCount,
        getAvengers<span class="pl-k">:</span> getAvengers,
        ready<span class="pl-k">:</span> ready
    };

    <span class="pl-k">return</span> service;

    <span class="pl-c">////////////</span>

    <span class="pl-k">function</span> <span class="pl-en">getAvengers</span>() {
        <span class="pl-c">// implementation details go here</span>
    }

    <span class="pl-k">function</span> <span class="pl-en">getAvengerCount</span>() {
        <span class="pl-c">// implementation details go here</span>
    }

    <span class="pl-k">function</span> <span class="pl-en">getAvengersCast</span>() {
        <span class="pl-c">// implementation details go here</span>
    }

    <span class="pl-k">function</span> <span class="pl-en">prime</span>() {
        <span class="pl-c">// implementation details go here</span>
    }

    <span class="pl-k">function</span> <span class="pl-en">ready</span>(<span class="pl-smi">nextPromises</span>) {
        <span class="pl-c">// implementation details go here</span>
    }
}</pre></div></li>
</ul>