---
api_specs:
- filename: administrative-office-of-the-u-s-courts-cases-api-openapi.yml
  format: yaml
  label: Administrative Office of the U.S. Courts Cases API
  slug: administrative-office-of-the-u-s-courts-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/administrative-office-of-the-u-s-courts/openapi/administrative-office-of-the-u-s-courts-cases-api-openapi.yml
- filename: administrative-office-of-the-u-s-courts-parties-api-openapi.yml
  format: yaml
  label: Administrative Office of the U.S. Courts Parties API
  slug: administrative-office-of-the-u-s-courts-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/administrative-office-of-the-u-s-courts/openapi/administrative-office-of-the-u-s-courts-parties-api-openapi.yml
- filename: administrative-office-of-the-u-s-courts-services-api-openapi.yml
  format: yaml
  label: Administrative Office of the U.S. Courts Services API
  slug: administrative-office-of-the-u-s-courts-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/administrative-office-of-the-u-s-courts/openapi/administrative-office-of-the-u-s-courts-services-api-openapi.yml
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
  domain: uscourts.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - cisco
  - microsoft
hosts:
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: www.uscourts.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: pacer.uscourts.gov
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: qa-pcl.uscourts.gov
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Administrative Office of the U.S. Courts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Administrative Office of the U.S. Courts, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Administrative Office of the U.S. Courts
provider_slug: administrative-office-of-the-u-s-courts
slug: administrative-office-of-the-u-s-courts-domain-security
source_filename: administrative-office-of-the-u-s-courts-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uscourts.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pacer.uscourts.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: qa-pcl.uscourts.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\ndomains:\n- domain: uscourts.gov\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - cisco\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/administrative-office-of-the-u-s-courts/security/administrative-office-of-the-u-s-courts-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Courts
- Federal Government
- Legal
- PACER
- Case Records
- Judiciary
- Open Data
---
