---
api_specs:
- filename: augment-1-rest-api-openapi.yml
  format: yaml
  label: Augment Rest API
  slug: augment-1-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment-1/openapi/augment-1-rest-api-openapi.yml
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
  domain: augment.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb  3 20:04:21 2027 GMT
  host: www.augment.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 15:30:18 2027 GMT
  host: developers.augment.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: webservice.augment.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Augment Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Augment, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Augment
provider_slug: augment-1
slug: augment-1-domain-security
source_filename: augment-1-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.augment.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 20:04:21 2027 GMT\n  hsts: false\n- host: developers.augment.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 15:30:18 2027 GMT\n  hsts: false\n- host: webservice.augment.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: augment.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/augment-1/security/augment-1-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Augmented Reality
- E-Commerce
- 3D Visualization
- Software-as-a-Service
---
