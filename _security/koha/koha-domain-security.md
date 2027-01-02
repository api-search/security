---
api_specs:
- filename: koha-patrons-api-openapi.yml
  format: yaml
  label: Koha Patrons API
  slug: koha-patrons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koha/openapi/koha-patrons-api-openapi.yml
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
  domain: koha-community.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  9 17:25:41 2027 GMT
  host: koha-community.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 18:01:22 2027 GMT
  host: api.koha-community.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Koha Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Koha, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Koha
provider_slug: koha
slug: koha-domain-security
source_filename: koha-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: koha-community.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:25:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.koha-community.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 18:01:22 2027 GMT\n  hsts: false\ndomains:\n- domain: koha-community.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/koha/security/koha-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Library
- Open Source
- ILS
- Community
- Software
---
