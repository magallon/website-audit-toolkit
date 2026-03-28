# SEO Templates — Full Reference

## Sitemap XML Example
```xml



  
    https://example.com/
    2025-01-15
    monthly
    1.0
  

  
    https://example.com/solutions/
    2025-01-15
    monthly
    0.8
  

  
    https://example.com/demo/
    2025-01-15
    monthly
    0.9
  

  
    https://example.com/pricing/
    2025-01-15
    monthly
    0.8
  

  
    https://example.com/case-studies/
    2025-01-15
    monthly
    0.7
  

  
    https://example.com/contact/
    2025-01-15
    yearly
    0.6
  


```

**changefreq guide for B2B:**
- Homepage, demo, solutions, pricing: `monthly`
- Case studies: `monthly`
- Contact, privacy policy, terms: `yearly`

## JSON-LD — Organization (Homepage)
```html

{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "[Company Name]",
  "url": "https://example.com",
  "logo": {
    "@type": "ImageObject",
    "url": "https://example.com/assets/images/logo.png",
    "width": 200,
    "height": 60
  },
  "description": "[Company description — what the product does]",
  "address": {
    "@type": "PostalAddress",
    "addressCountry": "[Country code]",
    "addressLocality": "[City]"
  },
  "contactPoint": {
    "@type": "ContactPoint",
    "contactType": "sales",
    "email": "[contact email]",
    "availableLanguage": "[Language]"
  },
  "sameAs": [
    "[LinkedIn URL]"
  ]
}

```

## JSON-LD — SoftwareApplication
```html

{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "[Product Name]",
  "applicationCategory": "BusinessApplication",
  "operatingSystem": "Web",
  "description": "[Product description]",
  "offers": {
    "@type": "Offer",
    "price": "[price]",
    "priceCurrency": "[currency]",
    "priceSpecification": {
      "@type": "UnitPriceSpecification",
      "price": "[price]",
      "priceCurrency": "[currency]",
      "unitText": "[billing period]"
    }
  },
  "featureList": [
    "[Feature 1]",
    "[Feature 2]",
    "[Feature 3]"
  ]
}

```

## JSON-LD — FAQPage
```html

{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "[Question text]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[Answer text]"
      }
    },
    {
      "@type": "Question",
      "name": "[Question text]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[Answer text]"
      }
    }
  ]
}

```

## JSON-LD — HowTo
```html

{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "[Process title]",
  "description": "[Process description]",
  "totalTime": "[ISO 8601 duration]",
  "step": [
    {
      "@type": "HowToStep",
      "position": 1,
      "name": "[Step title]",
      "text": "[Step description]"
    },
    {
      "@type": "HowToStep",
      "position": 2,
      "name": "[Step title]",
      "text": "[Step description]"
    }
  ]
}

```

## JSON-LD — BreadcrumbList
```html

{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://example.com/"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "[Page Name]",
      "item": "https://example.com/[page]/"
    }
  ]
}

```

## Tools Reference

| Tool | Use | Free |
|------|-----|------|
| Google Rich Results Test | Validate JSON-LD schema | ✅ |
| Google PageSpeed Insights | Core Web Vitals and performance | ✅ |
| Google Search Console | Indexation, coverage, CWV in production | ✅ |
| Schema.org Validator | Additional schema validation | ✅ |
| W3C Link Checker | Verify broken links | ✅ |
| Facebook Open Graph Debugger | Validate OG tags | ✅ |
| LinkedIn Post Inspector | Verify preview on LinkedIn | ✅ |