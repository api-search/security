---
api_specs:
- filename: ikea-availability-api-openapi.yml
  format: yaml
  label: IKEA Availability API
  slug: ikea-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ikea/openapi/ikea-availability-api-openapi.yml
- filename: ikea-categories-api-openapi.yml
  format: yaml
  label: IKEA Categories API
  slug: ikea-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ikea/openapi/ikea-categories-api-openapi.yml
- filename: ikea-parts-api-openapi.yml
  format: yaml
  label: IKEA Parts API
  slug: ikea-parts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ikea/openapi/ikea-parts-api-openapi.yml
- filename: ikea-stores-api-openapi.yml
  format: yaml
  label: IKEA Stores API
  slug: ikea-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ikea/openapi/ikea-stores-api-openapi.yml
- filename: ikea-products-api-openapi.yml
  format: yaml
  label: IKEA Products API
  slug: ikea-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ikea/openapi/ikea-products-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: ikea.com
  spf: true
- caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: ingka.com
  spf: true
hosts:
- cert_expires: Jan 29 16:05:23 2027 GMT
  host: www.ikea.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 23 10:31:50 2027 GMT
  host: api.salesitem.ingka.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 25 19:31:22 2027 GMT
  host: api.prod.apo.ingka.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: IKEA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IKEA, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: IKEA
provider_slug: ikea
slug: ikea-domain-security
source_filename: ikea-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ikea.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:05:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.salesitem.ingka.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 10:31:50 2027 GMT\n  hsts: null\n- host: api.prod.apo.ingka.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:31:22 2027 GMT\n  hsts: null\ndomains:\n- domain: ikea.com\n  dnssec: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n- domain: ingka.com\n  dnssec: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\
  \n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ikea/security/ikea-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Retail
- Home Furnishings
- Consumer Products
- Open Source
- Community
- Unofficial API
- Smart Home
- B2B
- Big-Box
- Buy Back
- Click and Collect
- Delivery
- E-Commerce
- Furniture
- Home Smart
- IKEA Family
- Kitchen
- Loyalty
- Mobile App
- Planning Tools
- Sustainability
- Swedish
---
