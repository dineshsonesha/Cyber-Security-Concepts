# 🔎 Google Dorking — Passive Reconnaissance Guide

> **Educational and Defensive Use Only**

## 📖 Introduction

**Google Dorking** means using advanced Google Search operators to find specific publicly indexed information.

It is commonly used during passive reconnaissance to search for:

- Public documents
- Specific file types
- Pages within a domain
- Keywords in page titles
- Keywords in URLs
- Publicly indexed technical information

Google Dorking does not directly attack a system. It filters information that Google has already indexed.

---

# 1️⃣ Reconnaissance

**Reconnaissance**, or **Recon**, is the process of collecting information about a target before security testing.

Information may include:

- Domain names
- Public webpages
- Documents
- Technologies
- Email formats
- Subdomains
- Public IP information
- Public code repositories

Recon should always remain within the approved scope.

---

# 2️⃣ Passive Information Gathering

Passive information gathering collects information without directly interacting with the target system.

Common passive sources include:

- Search engines
- Public code repositories
- Public cloud resources
- DNS and WHOIS records
- Certificate transparency logs
- Social media
- Public documents
- Company websites

---

# 3️⃣ What Is Google Dorking?

Google Dorking uses search operators such as:

```text
site:
filetype:
inurl:
intitle:
intext:
```

These operators help narrow search results to a particular:

- Website
- Domain
- File type
- URL pattern
- Page title
- Text phrase

---

# 4️⃣ Important Search Rules

## Do Not Add a Space After an Operator

Correct:

```text
site:example.com
```

Incorrect:

```text
site: example.com
```

## Use Quotation Marks for Exact Phrases

```text
"machine learning"
```

## Combine Operators

```text
site:example.edu filetype:pdf "lecture notes"
```

---

# 5️⃣ Main Google Search Operators

## `site:` — Search Within a Website or Domain

Limits results to a specific website or domain.

### Syntax

```text
keyword site:domain.com
```

### Example

```text
iphone site:amazon.com
```

### Use Case

Find iPhone-related pages indexed within Amazon.

### Search an Entire Domain Type

```text
"computer science" site:.edu
```

---

## `filetype:` — Search for a Specific File Type

Finds files with a particular extension.

### Syntax

```text
keyword filetype:extension
```

### Example

```text
site:.edu filetype:pdf "lecture notes"
```

### Common File Types

```text
filetype:pdf
filetype:docx
filetype:pptx
filetype:xlsx
filetype:txt
```

---

## `inurl:` — Match a Word in the URL

Finds pages containing a particular word in their URL.

### Syntax

```text
inurl:keyword
```

### Example

```text
site:nytimes.com inurl:blog
```

### Use Case

Find pages on the New York Times website whose URLs contain `blog`.

---

## `intitle:` — Match a Word in the Page Title

Finds pages containing a word or phrase in the title.

### Syntax

```text
intitle:keyword
```

### Example

```text
site:bbc.com intitle:Climate
```

### Exact Phrase Example

```text
intitle:"cyber security"
```

---

## `intext:` — Match Text in the Page Body

Finds pages containing specific text in the visible page content.

### Syntax

```text
intext:keyword
```

### Example

```text
site:allrecipes.com intext:"chocolate cake"
```

---

## `allinurl:` — Require Multiple Words in the URL

Finds pages whose URL contains all listed words.

### Syntax

```text
allinurl:word1 word2
```

### Example

```text
site:theguardian.com allinurl:news 2024
```

### Note

`allinurl:` normally applies to all words written after the operator.

---

## `allintitle:` — Require Multiple Words in the Title

Finds pages whose title contains all listed words.

### Syntax

```text
allintitle:word1 word2
```

### Example

```text
allintitle:"machine learning" survey site:acm.org
```

---

## `related:` — Find Similar Websites

May return websites related to a known domain.

### Syntax

```text
related:domain.com
```

### Example

```text
related:stackoverflow.com
```

### Note

Google may return limited or inconsistent results for this operator.

---

# 6️⃣ Additional Useful Operators

## Quotation Marks `" "` — Exact Phrase

```text
"network security"
```

Returns results containing the exact phrase.

---

## Minus `-` — Exclude a Word

```text
python tutorial -snake
```

Excludes results containing `snake`.

---

## `OR` — Search for Either Term

```text
filetype:pdf OR filetype:pptx "cyber security"
```

`OR` should be written in uppercase.

---

## Parentheses `( )` — Group Search Conditions

```text
(site:example.com OR site:example.org) filetype:pdf
```

---

## Asterisk `*` — Wildcard Placeholder

```text
"how to * linux"
```

The asterisk may represent one or more unknown words.

---

## Number Range `..`

Searches within a numeric range.

```text
laptop $500..$900
```

---

# 7️⃣ Safe Educational Examples

## Find Public PDF Notes

```text
site:.edu filetype:pdf "cyber security"
```

## Find Public Presentations

```text
site:.edu filetype:pptx "network security"
```

## Find Pages with a Word in the Title

```text
site:owasp.org intitle:"web security"
```

## Find Documentation Pages

```text
site:docs.python.org inurl:library
```

## Find a Phrase on a Specific Site

```text
site:kali.org intext:"penetration testing"
```

## Exclude Unwanted Results

```text
linux installation -windows
```

## Search Multiple File Types

```text
"cloud computing" (filetype:pdf OR filetype:pptx)
```

---

# 8️⃣ Operators with Limited or Removed Support

## `cache:` — No Longer Supported

Older tutorials may show:

```text
cache:example.com
```

Google removed the cached-page feature and the `cache:` operator is no longer supported.

Do not depend on it in current Google searches.

---

## `link:` — Limited or Unsupported

Older tutorials may show:

```text
link:harvard.edu
```

This operator is not reliable for backlink research and may return incomplete or no results.

For a website you own, use Google Search Console’s **Links** report instead.

---

# 9️⃣ Combining Operators

Operators can be combined to create more focused searches.

## Example 1: Public PDF Documents on One Domain

```text
site:example.edu filetype:pdf "data science"
```

## Example 2: Search Titles and File Types

```text
site:acm.org intitle:"machine learning" filetype:pdf
```

## Example 3: Search URL and Exact Phrase

```text
site:example.com inurl:blog "cyber security"
```

## Example 4: Search Two File Types

```text
site:.edu "network security" (filetype:pdf OR filetype:pptx)
```

---

# 🔟 Defensive Use of Google Dorking

Website owners can use Google operators to review what Google has indexed about their own website.

## Check Indexed Pages

```text
site:yourdomain.com
```

## Check Indexed PDF Files

```text
site:yourdomain.com filetype:pdf
```

## Check Indexed Office Documents

```text
site:yourdomain.com (filetype:docx OR filetype:xlsx OR filetype:pptx)
```

## Check Public Login Pages

```text
site:yourdomain.com inurl:login
```

## Check Publicly Indexed Backup Names

```text
site:yourdomain.com inurl:backup
```

Only perform these searches for a domain you own or are authorized to review.

---

# 🛡️ Defensive Actions

If sensitive information from your own website appears in Google:

1. Remove the file or page from the public server
2. Add authentication where required
3. Correct access permissions
4. Remove confidential data from public documents
5. Return an appropriate `404` or `410` response
6. Use Google Search Console removal tools
7. Request re-indexing after fixing the issue
8. Rotate any exposed passwords, keys, or tokens

A `robots.txt` rule alone does not securely protect confidential information.

---

# 📊 Operator Summary Table

| Operator | Purpose | Example |
|---|---|---|
| `site:` | Search within a domain | `site:example.com linux` |
| `filetype:` | Find a file type | `filetype:pdf "lecture notes"` |
| `inurl:` | Match a URL word | `inurl:blog` |
| `intitle:` | Match a title word | `intitle:"cyber security"` |
| `intext:` | Match page text | `intext:"data science"` |
| `allinurl:` | Match all URL words | `allinurl:news 2024` |
| `allintitle:` | Match all title words | `allintitle:machine learning` |
| `related:` | Find similar sites | `related:stackoverflow.com` |
| `" "` | Exact phrase | `"network security"` |
| `-` | Exclude a term | `python -snake` |
| `OR` | Match either option | `pdf OR pptx` |
| `( )` | Group operators | `(pdf OR pptx)` |
| `*` | Wildcard | `"learn * linux"` |
| `..` | Number range | `$500..$900` |

---

# 📊 Observation Table

| Activity | Query | Observation |
|---|---|---|
| Domain Search | `site:example.com` | Results were limited to one domain |
| PDF Search | `filetype:pdf "lecture notes"` | PDF documents were displayed |
| URL Search | `inurl:blog` | URLs containing `blog` were displayed |
| Title Search | `intitle:Climate` | Pages with Climate in the title were displayed |
| Text Search | `intext:"chocolate cake"` | Pages containing the exact phrase were displayed |
| Combined Search | `site:.edu filetype:pdf "cyber security"` | Public educational PDFs were found |
| Exclusion Search | `python -snake` | Results containing the excluded term were reduced |

---

# ✅ Result

Google advanced search operators were used to perform safe passive information gathering.

The following operators were studied:

```text
site:
filetype:
inurl:
intitle:
intext:
allinurl:
allintitle:
related:
```

Search modifiers such as quotation marks, minus, `OR`, parentheses, wildcards, and number ranges were also reviewed.

The activity demonstrated how public search results can be filtered during authorized reconnaissance and defensive exposure reviews.

---

# 🧠 Key Learning Outcomes

After completing this guide, you should understand:

- What reconnaissance means
- What passive information gathering means
- What Google Dorking is
- How advanced search operators work
- How to combine multiple operators
- Why `cache:` should no longer be used
- Why `link:` is unreliable
- How website owners can review indexed information
- Why public search results must still be handled ethically

---

# 📚 References

- Google Search Help — Refine Google Searches
- Google Search Central — Search Operators
- Google Search Console — Links Report
- Google Search Central — Removing Information from Google

---

> Use Google Dorking responsibly and only for legal, ethical, and defensive research.
