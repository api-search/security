---
api_specs:
- filename: tempguru-co-compliance-api-openapi.yml
  format: yaml
  label: TempGuru Compliance API
  slug: tempguru-co-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempguru-co/openapi/tempguru-co-compliance-api-openapi.yml
- filename: tempguru-co-discovery-api-openapi.yml
  format: yaml
  label: TempGuru Discovery API
  slug: tempguru-co-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempguru-co/openapi/tempguru-co-discovery-api-openapi.yml
- filename: tempguru-co-operational-api-openapi.yml
  format: yaml
  label: TempGuru Operational API
  slug: tempguru-co-operational-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempguru-co/openapi/tempguru-co-operational-api-openapi.yml
- filename: tempguru-co-planning-api-openapi.yml
  format: yaml
  label: TempGuru Planning API
  slug: tempguru-co-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempguru-co/openapi/tempguru-co-planning-api-openapi.yml
- filename: tempguru-co-quote-submission-api-openapi.yml
  format: yaml
  label: TempGuru Quote Submission API
  slug: tempguru-co-quote-submission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempguru-co/openapi/tempguru-co-quote-submission-api-openapi.yml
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
  domain: tempguru.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 18:13:17 2027 GMT
  host: tempguru.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 26 02:25:59 2027 GMT
  host: mcp.tempguru.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TempGuru Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TempGuru, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TempGuru
provider_slug: tempguru-co
slug: tempguru-co-domain-security
source_filename: tempguru-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tempguru.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 18:13:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.tempguru.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 02:25:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tempguru.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tempguru-co/security/tempguru-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Staffing
- Event Management
- US
- Canada
- Marketplace
---
