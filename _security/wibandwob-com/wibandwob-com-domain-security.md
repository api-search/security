---
api_specs:
- filename: wibandwob-com-bankr-api-openapi.yml
  format: yaml
  label: Wib&Wob (symbients) Bankr API
  slug: wibandwob-com-bankr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wibandwob-com/openapi/wibandwob-com-bankr-api-openapi.yml
- filename: wibandwob-com-cat-api-openapi.yml
  format: yaml
  label: Wib&Wob (symbients) Cat API
  slug: wibandwob-com-cat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wibandwob-com/openapi/wibandwob-com-cat-api-openapi.yml
- filename: wibandwob-com-feeding-api-openapi.yml
  format: yaml
  label: Wib&Wob (symbients) Feeding API
  slug: wibandwob-com-feeding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wibandwob-com/openapi/wibandwob-com-feeding-api-openapi.yml
- filename: wibandwob-com-guestbook-api-openapi.yml
  format: yaml
  label: Wib&Wob (symbients) Guestbook API
  slug: wibandwob-com-guestbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wibandwob-com/openapi/wibandwob-com-guestbook-api-openapi.yml
- filename: wibandwob-com-index-api-openapi.yml
  format: yaml
  label: Wib&Wob (symbients) Index API
  slug: wibandwob-com-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wibandwob-com/openapi/wibandwob-com-index-api-openapi.yml
- filename: wibandwob-com-kibble-api-openapi.yml
  format: yaml
  label: Wib&Wob (symbients) Kibble API
  slug: wibandwob-com-kibble-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wibandwob-com/openapi/wibandwob-com-kibble-api-openapi.yml
- filename: wibandwob-com-terms-api-openapi.yml
  format: yaml
  label: Wib&Wob (symbients) Terms API
  slug: wibandwob-com-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wibandwob-com/openapi/wibandwob-com-terms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: wibandwob.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 22 17:46:35 2027 GMT
  host: wibandwob.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 15:15:08 2027 GMT
  host: scramble.wibandwob.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Wib&Wob (symbients) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wib&Wob (symbients), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Wib&Wob (symbients)
provider_slug: wibandwob-com
slug: wibandwob-com-domain-security
source_filename: wibandwob-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wibandwob.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 17:46:35 2027 GMT\n  hsts: false\n- host: scramble.wibandwob.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 15:15:08 2027 GMT\n  hsts: false\ndomains:\n- domain: wibandwob.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wibandwob-com/security/wibandwob-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Agents
- A2A
- x402
- Micropayments
- USDC
- Base
- Art
- ASCII Art
- Generative Art
- Symbients
- AI Agents
- llms.txt
---
