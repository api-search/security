---
api_specs:
- filename: lastscanned-com-tracking-api-openapi.yml
  format: yaml
  label: lastscanned Tracking API
  slug: lastscanned-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastscanned-com/openapi/lastscanned-com-tracking-api-openapi.yml
- filename: lastscanned-com-rates-api-openapi.yml
  format: yaml
  label: lastscanned Rates API
  slug: lastscanned-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastscanned-com/openapi/lastscanned-com-rates-api-openapi.yml
- filename: lastscanned-com-address-verification-api-openapi.yml
  format: yaml
  label: lastscanned Address Verification API
  slug: lastscanned-com-address-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastscanned-com/openapi/lastscanned-com-address-verification-api-openapi.yml
- filename: lastscanned-com-webhooks-api-openapi.yml
  format: yaml
  label: lastscanned Webhooks API
  slug: lastscanned-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastscanned-com/openapi/lastscanned-com-webhooks-api-openapi.yml
- filename: lastscanned-com-account-api-openapi.yml
  format: yaml
  label: lastscanned Account API
  slug: lastscanned-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastscanned-com/openapi/lastscanned-com-account-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lastscanned.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 02:45:43 2027 GMT
  host: lastscanned.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 24 21:19:57 2027 GMT
  host: docs.lastscanned.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 24 17:28:04 2027 GMT
  host: api.lastscanned.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: lastscanned Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for lastscanned, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: lastscanned
provider_slug: lastscanned-com
slug: lastscanned-com-domain-security
source_filename: lastscanned-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lastscanned.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:45:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.lastscanned.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 21:19:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lastscanned.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 17:28:04 2027 GMT\n  hsts: false\ndomains:\n- domain: lastscanned.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lastscanned-com/security/lastscanned-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Tracking
- Logistics
- MCP
- Shipping
- Package Tracking
- Address Verification
- Agentic Payments
---
