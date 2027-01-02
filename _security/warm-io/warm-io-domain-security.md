---
api_specs:
- filename: warm-io-automation-api-openapi.yml
  format: yaml
  label: Warm Automation API
  slug: warm-io-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warm-io/openapi/warm-io-automation-api-openapi.yml
- filename: warm-io-export-api-openapi.yml
  format: yaml
  label: Warm Export API
  slug: warm-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warm-io/openapi/warm-io-export-api-openapi.yml
- filename: warm-io-handoffs-api-openapi.yml
  format: yaml
  label: Warm Handoffs API
  slug: warm-io-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warm-io/openapi/warm-io-handoffs-api-openapi.yml
- filename: warm-io-verification-api-openapi.yml
  format: yaml
  label: Warm Verification API
  slug: warm-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warm-io/openapi/warm-io-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: warm.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 15:38:48 2027 GMT
  host: warm.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Warm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Warm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Warm
provider_slug: warm-io
slug: warm-io-domain-security
source_filename: warm-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: warm.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 15:38:48 2027 GMT\n  hsts: false\ndomains:\n- domain: warm.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/warm-io/security/warm-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Personal Finance
- Dashboards
- Banking
- Budgeting
- Artificial Intelligence
---
