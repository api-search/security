---
api_specs:
- filename: turbometrics-io-account-api-openapi.yml
  format: yaml
  label: Turbometrics Account API
  slug: turbometrics-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-account-api-openapi.yml
- filename: turbometrics-io-alerts-api-openapi.yml
  format: yaml
  label: Turbometrics Alerts API
  slug: turbometrics-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-alerts-api-openapi.yml
- filename: turbometrics-io-changes-api-openapi.yml
  format: yaml
  label: Turbometrics Changes API
  slug: turbometrics-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-changes-api-openapi.yml
- filename: turbometrics-io-domains-api-openapi.yml
  format: yaml
  label: Turbometrics Domains API
  slug: turbometrics-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-domains-api-openapi.yml
- filename: turbometrics-io-live-data-rum-api-openapi.yml
  format: yaml
  label: Turbometrics Live data (RUM) API
  slug: turbometrics-io-live-data-rum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-live-data-rum-api-openapi.yml
- filename: turbometrics-io-scans-api-openapi.yml
  format: yaml
  label: Turbometrics Scans API
  slug: turbometrics-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-scans-api-openapi.yml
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
  domain: turbometrics.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 22:34:00 2027 GMT
  host: turbometrics.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Turbometrics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Turbometrics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Turbometrics
provider_slug: turbometrics-io
slug: turbometrics-io-domain-security
source_filename: turbometrics-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: turbometrics.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 22:34:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: turbometrics.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/turbometrics-io/security/turbometrics-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Performance
- Monitoring
- GDPR
- Analytics
---
