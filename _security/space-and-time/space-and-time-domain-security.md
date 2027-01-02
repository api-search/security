---
api_specs:
- filename: space-and-time-openapi-generated.yml
  format: yaml
  label: Space and Time API
  slug: space-and-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/space-and-time/openapi/_ae-authored/space-and-time-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: spaceandtime.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - slack
hosts:
- cert_expires: Feb 10 05:05:45 2027 GMT
  host: spaceandtime.io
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
name: Space and Time Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Space and Time, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Space and Time
provider_slug: space-and-time
slug: space-and-time-domain-security
source_filename: space-and-time-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spaceandtime.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 05:05:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: spaceandtime.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/space-and-time/security/space-and-time-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Data
- Artificial Intelligence
- Finance
- Enterprise
- Verification
- Smart Contracts
---
