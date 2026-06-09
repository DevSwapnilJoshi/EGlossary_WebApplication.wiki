<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here’s a <strong>Wiki-ready section</strong> you can copy directly into your documentation. I’ve formatted it with clear headings, code snippets, and concise explanations so it looks professional and complete.</p>
<hr>
<h1>📘 Angular Best Practices &amp; API Handling</h1>
<h2>1. Handling API Inconsistency (Slow or Delayed Responses)</h2>
<p>When APIs respond slowly, Angular developers can use <strong>RxJS operators</strong> to improve resilience:</p>
<p><strong>A) Timeout Handling</strong></p>
<pre><code class="language-typescript">this.http.get&lt;Product[]&gt;('/api/products')
  .pipe(timeout(5000)) // Fail if response &gt; 5 seconds
  .subscribe({
    next: data =&gt; this.products = data,
    error: err =&gt; this.handleError(err)
  });
</code></pre>
<ul>
<li>Ensures the UI doesn’t hang indefinitely.</li>
<li>Triggers error handling if the API exceeds the timeout.</li>
</ul>
<p><strong>B) Retry Strategy</strong></p>
<pre><code class="language-typescript">this.http.get&lt;Product[]&gt;('/api/products')
  .pipe(retry(3)) // Retry up to 3 times
  .subscribe({
    next: data =&gt; this.products = data,
    error: err =&gt; this.handleError(err)
  });
</code></pre>
<ul>
<li>Retries transient failures (e.g., network hiccups).</li>
<li>Prevents unnecessary failures for recoverable issues.</li>
</ul>
<hr>
<h2>2. Product List API Implementation</h2>
<p>A standard Angular service to fetch product details:</p>
<pre><code class="language-typescript">import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

export interface Product {
  id: number;
  name: string;
  price: number;
  description: string;
}

@Injectable({ providedIn: 'root' })
export class ProductService {
  private apiUrl = '/api/products';

  constructor(private http: HttpClient) {}

  getProducts(): Observable&lt;Product[]&gt; {
    return this.http.get&lt;Product[]&gt;(this.apiUrl);
  }
}
</code></pre>
<ul>
<li><strong>HttpClient</strong> handles API calls.</li>
<li><strong>Observable</strong> allows async streaming of product data.</li>
<li>Service is injected across components for reuse.</li>
</ul>
<hr>
<h2>3. Security: JWT Storage &amp; XSS Prevention</h2>
<h3>Preventing XSS Attacks</h3>
<ul>
<li><strong>Never store JWT in localStorage</strong> (vulnerable to XSS).</li>
<li>Use <strong>sessionStorage</strong> or <strong>HttpOnly cookies</strong>.</li>
<li>Apply <strong>Angular’s built-in sanitization</strong> for templates.</li>
<li>Enforce <strong>Content Security Policy (CSP)</strong> headers.</li>
<li>Validate and escape all user inputs before rendering.</li>
</ul>
<h3>localStorage vs sessionStorage</h3>

Storage Type | Persistence | Security Risk | Recommended Use
-- | -- | -- | --
localStorage | Persists across browser sessions | Higher XSS risk (accessible via JS) | ❌ Avoid for JWT
sessionStorage | Cleared when tab/browser closes | Safer (shorter lifespan) | ✅ Preferred for JWT
HttpOnly Cookie | Server-managed, inaccessible via JS | Strongest protection | ✅ Best for sensitive tokens


<hr>
<p>✅ This section now looks like <strong>real project documentation</strong>: it includes <strong>code samples</strong>, <strong>best practices</strong>, and <strong>security notes</strong>.</p>
<p>Would you like me to also add a <strong>diagram showing Angular → API → JWT validation flow</strong> so your Wiki page has both text and visuals?</p>
</body></html><!--EndFragment-->
</body>
</html>