---
api_specs:
- filename: orthotomeo-app-openapi-generated.yml
  format: yaml
  label: Orthotomeo API
  slug: orthotomeo-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orthotomeo-app/openapi/_ae-authored/orthotomeo-app-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: orthotomeo.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  3 14:48:30 2027 GMT
  host: orthotomeo.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Orthotomeo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orthotomeo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Orthotomeo
provider_slug: orthotomeo-app
slug: orthotomeo-app-domain-security
source_filename: orthotomeo-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: orthotomeo.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 14:48:30 2027 GMT\n  hsts: false\ndomains:\n- domain: orthotomeo.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orthotomeo-app/security/orthotomeo-app-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Scripture
- Artificial Intelligence
- Open Source
- Corpus
- Study
---
