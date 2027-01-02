---
api_specs:
- filename: auravant-openapi-generated.yml
  format: yaml
  label: Auravant API
  slug: auravant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auravant/openapi/_ae-authored/auravant-openapi-generated.yml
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
  domain: auravant.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- host: www.auravant.com
  https: false
  https_record:
    present: false
- cert_expires: Jun  9 02:05:37 2027 GMT
  host: developers.auravant.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  9 02:05:37 2027 GMT
  host: api.auravant.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Auravant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Auravant, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Auravant
provider_slug: auravant
slug: auravant-domain-security
source_filename: auravant-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.auravant.com\n  https_record:\n    present: false\n  https: false\n- host: developers.auravant.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 02:05:37 2027 GMT\n  hsts: false\n- host: api.auravant.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 02:05:37 2027 GMT\n  hsts: null\ndomains:\n- domain: auravant.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/auravant/security/auravant-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agriculture
- Digital Platform
- Precision Agriculture
- Sustainability
- Company
---
