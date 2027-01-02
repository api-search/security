---
api_specs:
- filename: donolink-activity-api-openapi.yml
  format: yaml
  label: DonoLink Activity API
  slug: donolink-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-activity-api-openapi.yml
- filename: donolink-alerts-api-openapi.yml
  format: yaml
  label: DonoLink Alerts API
  slug: donolink-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-alerts-api-openapi.yml
- filename: donolink-bot-api-openapi.yml
  format: yaml
  label: DonoLink Bot API
  slug: donolink-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-bot-api-openapi.yml
- filename: donolink-me-api-openapi.yml
  format: yaml
  label: DonoLink Me API
  slug: donolink-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-me-api-openapi.yml
- filename: donolink-stats-api-openapi.yml
  format: yaml
  label: DonoLink Stats API
  slug: donolink-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-stats-api-openapi.yml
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
  domain: donolink.eu
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: donolink.nl
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  2 06:37:27 2027 GMT
  host: donolink.eu
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 15 11:20:15 2027 GMT
  host: donolink.nl
  hsts: true
  hsts_max_age: 15552000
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
name: DonoLink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DonoLink, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: DonoLink
provider_slug: donolink
slug: donolink-domain-security
source_filename: donolink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: donolink.eu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 06:37:27 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: donolink.nl\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 11:20:15 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: donolink.eu\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: donolink.nl\n  dnssec: true\n\
  \  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/donolink/security/donolink-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Streaming
- Donations
- Europe
---
