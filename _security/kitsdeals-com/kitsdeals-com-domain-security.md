---
api_specs:
- filename: kitsdeals-com-feedback-api-openapi.yml
  format: yaml
  label: Kit’s Deals Feedback API
  slug: kitsdeals-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kitsdeals-com/openapi/kitsdeals-com-feedback-api-openapi.yml
- filename: kitsdeals-com-search-api-openapi.yml
  format: yaml
  label: Kit’s Deals Search API
  slug: kitsdeals-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kitsdeals-com/openapi/kitsdeals-com-search-api-openapi.yml
- filename: kitsdeals-com-watches-api-openapi.yml
  format: yaml
  label: Kit’s Deals Watches API
  slug: kitsdeals-com-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kitsdeals-com/openapi/kitsdeals-com-watches-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kitsdeals.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 20 16:14:39 2027 GMT
  host: kitsdeals.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 20 15:57:22 2027 GMT
  host: api.kitsdeals.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kit’s Deals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kit’s Deals, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kit’s Deals
provider_slug: kitsdeals-com
slug: kitsdeals-com-domain-security
source_filename: kitsdeals-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kitsdeals.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 16:14:39 2027 GMT\n  hsts: false\n- host: api.kitsdeals.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 15:57:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kitsdeals.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kitsdeals-com/security/kitsdeals-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Deals
- Artificial Intelligence
- Free
- Affiliates
- Monitoring
---
