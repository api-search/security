---
api_specs:
- filename: lemmebuyit-com-changes-api-openapi.yml
  format: yaml
  label: LemMeBuyIt Changes API
  slug: lemmebuyit-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmebuyit-com/openapi/lemmebuyit-com-changes-api-openapi.yml
- filename: lemmebuyit-com-promotions-api-openapi.yml
  format: yaml
  label: LemMeBuyIt Promotions API
  slug: lemmebuyit-com-promotions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmebuyit-com/openapi/lemmebuyit-com-promotions-api-openapi.yml
- filename: lemmebuyit-com-retailers-api-openapi.yml
  format: yaml
  label: LemMeBuyIt Retailers API
  slug: lemmebuyit-com-retailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmebuyit-com/openapi/lemmebuyit-com-retailers-api-openapi.yml
- filename: lemmebuyit-com-status-api-openapi.yml
  format: yaml
  label: LemMeBuyIt Status API
  slug: lemmebuyit-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmebuyit-com/openapi/lemmebuyit-com-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lemmebuyit.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 02:02:45 2027 GMT
  host: www.lemmebuyit.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 29 18:24:49 2027 GMT
  host: api.lemmebuyit.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LemMeBuyIt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LemMeBuyIt, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LemMeBuyIt
provider_slug: lemmebuyit-com
slug: lemmebuyit-com-domain-security
source_filename: lemmebuyit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lemmebuyit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 02:02:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.lemmebuyit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:24:49 2027 GMT\n  hsts: null\ndomains:\n- domain: lemmebuyit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lemmebuyit-com/security/lemmebuyit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Retail
- Real-Time Data
- Product Intelligence
- AI Agents
---
