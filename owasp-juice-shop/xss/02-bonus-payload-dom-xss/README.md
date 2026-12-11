# OWASP Juice Shop - Bonus Payload (DOM XSS)

**Challenge:** Bonus Payload  
**Difficulty:** ★★☆☆☆  
**Category:** XSS / DOM-based  
**Date Completed:** 11 December 2026  
**Status:** Solved

---

## Goal of the Challenge

Use the **specific bonus payload** (a SoundCloud iframe) in the DOM XSS vulnerability of the search functionality.

---

## Discovered Vulnerability

**DOM-based XSS** in the search feature.

The search query is taken from the URL hash / query parameter and inserted into the page using Angular’s `bypassSecurityTrustHtml`, which disables sanitization.

Relevant code (from sources):

```js
this.searchValue = this.sanitizer.bypassSecurityTrustHtml(t);
```

and later:

```js
ry('innerHTML', t.searchValue, Kw)
```

This allows arbitrary HTML/JavaScript to be rendered.

---

## HTTP / Payload Analysis

The required bonus payload is:

```html
<iframe width="100%" height="166" scrolling="no" frameborder="no" allow="autoplay" 
src="https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/tracks/771984076&color=%23ff5500&auto_play=true&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true">
</iframe>
```

It must be used in the search field (or directly in the URL):

```
http://localhost:3000/#/search?q=<URL-encoded iframe>
```

---

## Result of Exploitation

- The SoundCloud player appears in the search results area.
- Challenge **Bonus Payload** is marked as solved.
- This is an extension of the main DOM XSS challenge (the application tracks whether this exact payload was used).

---

## Screenshots

### Bonus Payload solved + SoundCloud player

![Bonus Payload solved](01-bonus-payload-solved.png)

---

## Prevention Methods

1. **Never use `bypassSecurityTrustHtml`** (or equivalent) with user-controlled data.
2. Use Angular’s built-in sanitization or a strict CSP.
3. Prefer text interpolation (`{{ }}`) instead of binding to `innerHTML`.
4. Implement a Content Security Policy that blocks unexpected iframes / external scripts.
5. Validate and encode all user input before reflecting it in the DOM.

---

## Key Takeaways

- DOM XSS occurs when client-side JavaScript takes data from an untrusted source (URL, hash, etc.) and writes it into the DOM without proper sanitization.
- `bypassSecurityTrustHtml` is a common footgun in Angular applications.
- Some challenges require a *very specific* payload to be triggered.

---

## References

- [OWASP Juice Shop – DOM XSS / Bonus Payload](https://pwning.owasp-juice.shop/companion-guide/latest/part2/xss.html)
- [OWASP – DOM Based XSS](https://owasp.org/www-community/attacks/DOM_Based_XSS)
