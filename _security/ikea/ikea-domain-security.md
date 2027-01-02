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
- bimi: true
  caa:
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:caa@inter.IKEA.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ikea.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - openai
- bimi: true
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ingka.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Jan 29 16:05:23 2027 GMT
  host: www.ikea.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 10:31:50 2027 GMT
  host: api.salesitem.ingka.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 19:31:22 2027 GMT
  host: api.prod.apo.ingka.com
  hsts: null
  https: true
  https_record:
    present: false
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
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ikea.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:05:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.salesitem.ingka.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 10:31:50 2027 GMT\n  hsts: null\n- host: api.prod.apo.ingka.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:31:22 2027 GMT\n  hsts: null\ndomains:\n- domain: ikea.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:caa@inter.IKEA.com\"\n  - 0 issue \"amazon.com\"\n  spf:\
  \ true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ingka.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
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
