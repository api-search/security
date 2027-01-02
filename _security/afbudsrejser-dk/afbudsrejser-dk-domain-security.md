---
api_specs:
- filename: afbudsrejser-dk-services-api-openapi.yml
  format: yaml
  label: afbudsrejser.dk Services API
  slug: afbudsrejser-dk-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afbudsrejser-dk/openapi/afbudsrejser-dk-services-api-openapi.yml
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
  domain: afbudsrejser.dk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 19:02:09 2027 GMT
  host: afbudsrejser.dk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 19:02:09 2027 GMT
  host: www.afbudsrejser.dk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: afbudsrejser.dk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for afbudsrejser.dk, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: afbudsrejser.dk
provider_slug: afbudsrejser-dk
slug: afbudsrejser-dk-domain-security
source_filename: afbudsrejser-dk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: afbudsrejser.dk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 19:02:09 2027 GMT\n  hsts: false\n- host: www.afbudsrejser.dk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 19:02:09 2027 GMT\n  hsts: false\ndomains:\n- domain: afbudsrejser.dk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/afbudsrejser-dk/security/afbudsrejser-dk-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Travel
- Marketplace
- Denmark
- Charter
- Packages
---
