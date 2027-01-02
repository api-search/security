---
api_specs:
- filename: fintelite-account-api-openapi.yml
  format: yaml
  label: Fintelite Account API
  slug: fintelite-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelite/openapi/fintelite-account-api-openapi.yml
- filename: fintelite-bank-statement-analysis-api-openapi.yml
  format: yaml
  label: Fintelite Bank Statement Analysis API
  slug: fintelite-bank-statement-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelite/openapi/fintelite-bank-statement-analysis-api-openapi.yml
- filename: fintelite-folders-api-openapi.yml
  format: yaml
  label: Fintelite Folders API
  slug: fintelite-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelite/openapi/fintelite-folders-api-openapi.yml
- filename: fintelite-forms-api-openapi.yml
  format: yaml
  label: Fintelite Forms API
  slug: fintelite-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelite/openapi/fintelite-forms-api-openapi.yml
- filename: fintelite-health-api-openapi.yml
  format: yaml
  label: Fintelite Health API
  slug: fintelite-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelite/openapi/fintelite-health-api-openapi.yml
- filename: fintelite-services-api-openapi.yml
  format: yaml
  label: Fintelite Services API
  slug: fintelite-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelite/openapi/fintelite-services-api-openapi.yml
- filename: fintelite-templates-api-openapi.yml
  format: yaml
  label: Fintelite Templates API
  slug: fintelite-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelite/openapi/fintelite-templates-api-openapi.yml
- filename: fintelite-upload-api-openapi.yml
  format: yaml
  label: Fintelite Upload API
  slug: fintelite-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelite/openapi/fintelite-upload-api-openapi.yml
- filename: fintelite-verifications-api-openapi.yml
  format: yaml
  label: Fintelite Verifications API
  slug: fintelite-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelite/openapi/fintelite-verifications-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: fintelite.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: anycheck.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 06:43:47 2027 GMT
  host: fintelite.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 01:43:21 2027 GMT
  host: docs.fintelite.ai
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
- cert_expires: Feb  5 22:20:59 2027 GMT
  host: api.anycheck.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fintelite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fintelite, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Fintelite
provider_slug: fintelite
slug: fintelite-domain-security
source_filename: fintelite-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fintelite.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 06:43:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.fintelite.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 01:43:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.anycheck.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 22:20:59 2027 GMT\n  hsts: null\ndomains:\n- domain: fintelite.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n \
  \ bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n- domain: anycheck.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fintelite/security/fintelite-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Document Intelligence
- Automation
- Fintech
---
