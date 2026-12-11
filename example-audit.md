# Example Audit: Phone and Desktop Core Web Vitals Failure

A self-started audit of a public Shopify store. The store name stays private. No fixes were applied to this store. This shows the kind of report I send.

## 1. Results

| Metric | Good | Result | Pass? |
|--------|------|--------|-------|
| LCP (main content shows), phone | 2.5 s or less | 2.6 s | Fail |
| INP (response to taps), phone | 200 ms or less | 315 ms | Fail |
| CLS (page jumping), desktop | 0.1 or less | 0.19 | Fail |

## 2. What is slowing the store down

| # | Problem found | Where |
|---|---------------|-------|
| 1 | The first big image is set to lazy load | Top of the page |
| 2 | Images are larger than needed (about half a megabyte can be saved) | Across the store |
| 3 | Three versions of jQuery load together | Theme and apps |
| 4 | Apps and widgets keep the phone busy for 7.1 seconds | Third-party scripts |

## 3. Fix plan (in order)
1. Stop lazy loading the first big image so the main content shows sooner
2. Remove the duplicate jQuery versions so only one loads
3. Delay or remove the heaviest apps and widgets to improve tap response
4. Resize oversized images to the space they fill
5. Find what makes the desktop page jump and reserve space for it

## 4. Before and after
No fixes were applied to this store, so there is no after result. On a client store, I test before and after every change and share both.

---

Want this audit run on your store? [Message me on Upwork](https://www.upwork.com/freelancers/~0146d6116bf5ce755f) and send your store link.
