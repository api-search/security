---
api_specs:
- filename: pluia-fr-openapi-generated.yml
  format: yaml
  label: Pluia API
  slug: pluia-fr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pluia-fr/openapi/_ae-authored/pluia-fr-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pluia.fr
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 29 01:50:37 2027 GMT
  host: pluia.fr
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
name: Pluia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pluia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Pluia
provider_slug: pluia-fr
slug: pluia-fr-domain-security
source_filename: pluia-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pluia.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 01:50:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pluia.fr\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pluia-fr/security/pluia-fr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- UrbanPlanning
- AI
- France
- RealEstate
---
