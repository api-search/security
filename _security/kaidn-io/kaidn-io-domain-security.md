---
api_specs:
- filename: kaidn-io-bulk-api-openapi.yml
  format: yaml
  label: Kaidn Bulk API
  slug: kaidn-io-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-bulk-api-openapi.yml
- filename: kaidn-io-checks-api-openapi.yml
  format: yaml
  label: Kaidn Checks API
  slug: kaidn-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-checks-api-openapi.yml
- filename: kaidn-io-config-api-openapi.yml
  format: yaml
  label: Kaidn Config API
  slug: kaidn-io-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-config-api-openapi.yml
- filename: kaidn-io-events-api-openapi.yml
  format: yaml
  label: Kaidn Events API
  slug: kaidn-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-events-api-openapi.yml
- filename: kaidn-io-lists-api-openapi.yml
  format: yaml
  label: Kaidn Lists API
  slug: kaidn-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-lists-api-openapi.yml
- filename: kaidn-io-privacy-api-openapi.yml
  format: yaml
  label: Kaidn Privacy API
  slug: kaidn-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-privacy-api-openapi.yml
- filename: kaidn-io-scoring-api-openapi.yml
  format: yaml
  label: Kaidn Scoring API
  slug: kaidn-io-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-scoring-api-openapi.yml
- filename: kaidn-io-service-api-openapi.yml
  format: yaml
  label: Kaidn Service API
  slug: kaidn-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-service-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kaidn.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 17:16:34 2027 GMT
  host: kaidn.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kaidn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kaidn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kaidn
provider_slug: kaidn-io
slug: kaidn-io-domain-security
source_filename: kaidn-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kaidn.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:16:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kaidn.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kaidn-io/security/kaidn-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fraud Detection
- Fraud Prevention
- Risk Scoring
- Device Fingerprinting
- IP Intelligence
- Email Verification
- Account Takeover
- Security
- MCP
---
