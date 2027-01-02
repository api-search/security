---
api_specs:
- filename: velexa-openapi-generated.yml
  format: yaml
  label: Velexa API
  slug: velexa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/velexa/openapi/_ae-authored/velexa-openapi-generated.yml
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
  domain: velexa.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 09:39:28 2027 GMT
  host: velexa.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 05:06:12 2027 GMT
  host: api.velexa.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 05:31:49 2027 GMT
  host: api-live.velexa.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Velexa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Velexa, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Velexa
provider_slug: velexa
slug: velexa-domain-security
source_filename: velexa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: velexa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 09:39:28 2027 GMT\n  hsts: false\n- host: api.velexa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 05:06:12 2027 GMT\n  hsts: false\n- host: api-live.velexa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 05:31:49 2027 GMT\n  hsts: false\ndomains:\n- domain: velexa.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/velexa/security/velexa-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- WealthTech
- Financial Services
- API Platform
- Institutional Investing
---
