---
api_specs:
- filename: california-privacy-protection-agency-download-api-openapi.yml
  format: yaml
  label: California Privacy Protection Agency Download API
  slug: california-privacy-protection-agency-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/california-privacy-protection-agency/openapi/california-privacy-protection-agency-download-api-openapi.yml
- filename: california-privacy-protection-agency-upload-api-openapi.yml
  format: yaml
  label: California Privacy Protection Agency Upload API
  slug: california-privacy-protection-agency-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/california-privacy-protection-agency/openapi/california-privacy-protection-agency-upload-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ca.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Feb 28 20:21:17 2027 GMT
  host: cppa.ca.gov
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 16:34:25 2027 GMT
  host: privacy.ca.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 06:56:06 2027 GMT
  host: api.drop.privacy.ca.gov
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: California Privacy Protection Agency Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for California Privacy Protection Agency, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: California Privacy Protection Agency
provider_slug: california-privacy-protection-agency
slug: california-privacy-protection-agency-domain-security
source_filename: california-privacy-protection-agency-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cppa.ca.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 20:21:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: privacy.ca.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 16:34:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.drop.privacy.ca.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 31 06:56:06 2027 GMT\n  hsts: null\ndomains:\n- domain: ca.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/california-privacy-protection-agency/security/california-privacy-protection-agency-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Government
- Privacy
- Data Brokers
- Regulatory Compliance
- Data Deletion
- Consumer Rights
- California
- Webhook
---
