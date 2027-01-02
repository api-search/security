---
api_specs:
- filename: seggwat-com-api-openapi.json
  format: json
  label: SeggWat Service API API
  slug: seggwat-service-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seggwat-com/openapi/_original/seggwat-com-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: seggwat.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 18:27:03 2027 GMT
  host: seggwat.com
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
name: SeggWat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SeggWat, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: SeggWat
provider_slug: seggwat-com
slug: seggwat-com-domain-security
source_filename: seggwat-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seggwat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 18:27:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: seggwat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seggwat-com/security/seggwat-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Feedback
- IndieHackers
- Software-as-a-Service
- Startups
- Widgets
---
