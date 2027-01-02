---
api_specs:
- filename: toughtongueai-com-public-api-openapi.yml
  format: yaml
  label: Tough Tongue AI Public API
  slug: toughtongueai-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toughtongueai-com/openapi/toughtongueai-com-public-api-openapi.yml
- filename: toughtongueai-com-public-v2-api-openapi.yml
  format: yaml
  label: Tough Tongue AI Public V2 API
  slug: toughtongueai-com-public-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toughtongueai-com/openapi/toughtongueai-com-public-v2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: toughtongueai.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: donraj.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  4 12:06:44 2027 GMT
  host: toughtongueai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 12:06:44 2027 GMT
  host: docs.toughtongueai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.xx.donraj.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tough Tongue AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tough Tongue AI, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Tough Tongue AI
provider_slug: toughtongueai-com
slug: toughtongueai-com-domain-security
source_filename: toughtongueai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toughtongueai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 12:06:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.toughtongueai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 12:06:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.xx.donraj.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: toughtongueai.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: donraj.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toughtongueai-com/security/toughtongueai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Sales
- Hiring
- Training
- Customer Service
- Education
---
