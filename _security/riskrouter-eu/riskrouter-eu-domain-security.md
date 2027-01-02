---
api_specs:
- filename: riskrouter-eu-evidence-api-openapi.yml
  format: yaml
  label: RiskRouter Evidence API
  slug: riskrouter-eu-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskrouter-eu/openapi/riskrouter-eu-evidence-api-openapi.yml
- filename: riskrouter-eu-keys-api-openapi.yml
  format: yaml
  label: RiskRouter Keys API
  slug: riskrouter-eu-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskrouter-eu/openapi/riskrouter-eu-keys-api-openapi.yml
- filename: riskrouter-eu-ledger-api-openapi.yml
  format: yaml
  label: RiskRouter Ledger API
  slug: riskrouter-eu-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskrouter-eu/openapi/riskrouter-eu-ledger-api-openapi.yml
- filename: riskrouter-eu-pricing-api-openapi.yml
  format: yaml
  label: RiskRouter Pricing API
  slug: riskrouter-eu-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskrouter-eu/openapi/riskrouter-eu-pricing-api-openapi.yml
- filename: riskrouter-eu-service-api-openapi.yml
  format: yaml
  label: RiskRouter Service API
  slug: riskrouter-eu-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskrouter-eu/openapi/riskrouter-eu-service-api-openapi.yml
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
  domain: riskrouter.eu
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
- cert_expires: Feb 16 09:53:34 2027 GMT
  host: riskrouter.eu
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
- cert_expires: Feb 16 09:44:00 2027 GMT
  host: api.riskrouter.eu
  hsts: null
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
name: RiskRouter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RiskRouter, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: RiskRouter
provider_slug: riskrouter-eu
slug: riskrouter-eu-domain-security
source_filename: riskrouter-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: riskrouter.eu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 09:53:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.riskrouter.eu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 09:44:00 2027 GMT\n  hsts: null\ndomains:\n- domain: riskrouter.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/riskrouter-eu/security/riskrouter-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Tamper-evident
- Compliance
- Finance
- Artificial Intelligence
---
