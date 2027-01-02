---
api_specs:
- filename: voila-norbert-openapi-generated.yml
  format: yaml
  label: Voila Norbert API
  slug: voila-norbert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voila-norbert/openapi/_ae-authored/voila-norbert-openapi-generated.yml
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
  domain: voilanorbert.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 19 22:10:34 2027 GMT
  host: voilanorbert.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 23 14:47:58 2027 GMT
  host: docs.voilanorbert.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: api.voilanorbert.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Voila Norbert Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Voila Norbert, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Voila Norbert
provider_slug: voila-norbert
slug: voila-norbert-domain-security
source_filename: voila-norbert-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voilanorbert.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 19 22:10:34 2027 GMT\n  hsts: false\n- host: docs.voilanorbert.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 14:47:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.voilanorbert.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: voilanorbert.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voila-norbert/security/voila-norbert-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Email Finder
- Email Verification
- Data Enrichment
- Lead Generation
- B2B Sales
---
