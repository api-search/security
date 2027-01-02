---
api_specs:
- filename: kindora-co-openapi-generated.yml
  format: yaml
  label: Kindora API
  slug: kindora-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kindora-co/openapi/_ae-authored/kindora-co-openapi-generated.yml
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
  domain: kindora.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 17 06:58:02 2027 GMT
  host: kindora.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 12:38:46 2027 GMT
  host: www.kindora.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: mcp.kindora.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kindora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kindora, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kindora
provider_slug: kindora-co
slug: kindora-co-domain-security
source_filename: kindora-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kindora.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 06:58:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.kindora.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 12:38:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.kindora.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: kindora.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kindora-co/security/kindora-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Non-Profit
- Funding
- Artificial Intelligence
- Data
- Social Impact
---
