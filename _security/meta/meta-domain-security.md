---
api_specs:
- filename: meta-custom-audiences-api-openapi.yml
  format: yaml
  label: Meta Custom Audiences API
  slug: meta-custom-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meta/openapi/meta-custom-audiences-api-openapi.yml
- filename: meta-pages-api-openapi.yml
  format: yaml
  label: Meta Pages API
  slug: meta-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meta/openapi/meta-pages-api-openapi.yml
- filename: meta-users-api-openapi.yml
  format: yaml
  label: Meta Users API
  slug: meta-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meta/openapi/meta-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; account=271b0beda0771d006aa3a6c11b05187d456d6c239b46cb5241196095b09c92af"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: meta.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - openai
  - slack
  - stripe
  - zoom
hosts:
- cert_expires: Dec 24 23:59:59 2026 GMT
  host: www.meta.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 2
    target: star.fallback.c10r.facebook.com.
  tls_version: TLSv1.3
- cert_expires: Dec 24 23:59:59 2026 GMT
  host: llama.developer.meta.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 2
    target: star.fallback.c10r.facebook.com.
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Meta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Meta, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Meta
provider_slug: meta
slug: meta-domain-security
source_filename: meta-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.meta.com\n  https_record:\n    present: true\n    priority: 2\n    target: star.fallback.c10r.facebook.com.\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: llama.developer.meta.com\n  https_record:\n    present: true\n    priority: 2\n    target: star.fallback.c10r.facebook.com.\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: meta.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; account=271b0beda0771d006aa3a6c11b05187d456d6c239b46cb5241196095b09c92af\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n\
  \  - hubspot\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  - zoom\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/meta/security/meta-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Meta
- Advertising
- Analytics
- Artificial Intelligence
- Messaging
- Social
- Social Media
- Virtual Reality
---
