---
api_specs:
- filename: nyria-io-alerts-api-openapi.yml
  format: yaml
  label: Nyria Alerts API
  slug: nyria-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyria-io/openapi/nyria-io-alerts-api-openapi.yml
- filename: nyria-io-orders-api-openapi.yml
  format: yaml
  label: Nyria Orders API
  slug: nyria-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyria-io/openapi/nyria-io-orders-api-openapi.yml
- filename: nyria-io-positions-api-openapi.yml
  format: yaml
  label: Nyria Positions API
  slug: nyria-io-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyria-io/openapi/nyria-io-positions-api-openapi.yml
- filename: nyria-io-webhook-api-openapi.yml
  format: yaml
  label: Nyria Webhook API
  slug: nyria-io-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyria-io/openapi/nyria-io-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nyria.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 16:51:57 2027 GMT
  host: nyria.io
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
- cert_expires: Feb 25 16:51:57 2027 GMT
  host: docs.nyria.io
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
- cert_expires: Feb 25 16:51:57 2027 GMT
  host: api.nyria.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nyria Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nyria, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Nyria
provider_slug: nyria-io
slug: nyria-io-domain-security
source_filename: nyria-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nyria.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 16:51:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.nyria.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 16:51:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.nyria.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 16:51:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: nyria.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nyria-io/security/nyria-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Trading
- Automation
- Alerts
- Brokerage
---
