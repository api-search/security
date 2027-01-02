---
api_specs:
- filename: makeswift-locale-api-openapi.yml
  format: yaml
  label: Makeswift Locale API
  slug: makeswift-locale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeswift/openapi/makeswift-locale-api-openapi.yml
- filename: makeswift-page-api-openapi.yml
  format: yaml
  label: Makeswift Page API
  slug: makeswift-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeswift/openapi/makeswift-page-api-openapi.yml
- filename: makeswift-site-api-openapi.yml
  format: yaml
  label: Makeswift Site API
  slug: makeswift-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeswift/openapi/makeswift-site-api-openapi.yml
- filename: makeswift-region-api-openapi.yml
  format: yaml
  label: Makeswift Region API
  slug: makeswift-region-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeswift/openapi/makeswift-region-api-openapi.yml
- filename: makeswift-swatch-api-openapi.yml
  format: yaml
  label: Makeswift Swatch API
  slug: makeswift-swatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeswift/openapi/makeswift-swatch-api-openapi.yml
- filename: makeswift-typography-api-openapi.yml
  format: yaml
  label: Makeswift Typography API
  slug: makeswift-typography-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeswift/openapi/makeswift-typography-api-openapi.yml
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
  dnssec_validated: false
  domain: makeswift.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Feb 27 04:27:37 2027 GMT
  host: makeswift.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 20:53:31 2027 GMT
  host: docs.makeswift.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 18 01:04:28 2027 GMT
  host: api.makeswift.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Makeswift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Makeswift, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Makeswift
provider_slug: makeswift
slug: makeswift-domain-security
source_filename: makeswift-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: makeswift.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 04:27:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.makeswift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:53:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.makeswift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 01:04:28 2027 GMT\n  hsts: null\ndomains:\n- domain: makeswift.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/makeswift/security/makeswift-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Visual-Page-Builder
- Website Builder
- Next.js
- Headless CMS
- Composable
- Content Management
- Web Development
- Developer Tools
---
