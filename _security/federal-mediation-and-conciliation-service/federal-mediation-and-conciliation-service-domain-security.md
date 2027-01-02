---
api_specs:
- filename: federal-mediation-and-conciliation-service-wp-routes-original.json
  format: json
  label: Federal Mediation and Conciliation Service Website (WordPress REST)
  slug: fmcs-gov-website-wordpress-rest
  spec_type: OpenAPI
  url: https://artifacts.apis.io/federal-mediation-and-conciliation-service/openapi/federal-mediation-and-conciliation-service-wp-routes-original.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fmcs.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: www.fmcs.gov
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Federal Mediation and Conciliation Service Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Federal Mediation and Conciliation Service, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Federal Mediation and Conciliation Service
provider_slug: federal-mediation-and-conciliation-service
slug: federal-mediation-and-conciliation-service-domain-security
source_filename: federal-mediation-and-conciliation-service-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fmcs.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: fmcs.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/federal-mediation-and-conciliation-service/security/federal-mediation-and-conciliation-service-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Labor
- Mediation
- Arbitration
- Dispute Resolution
- Government
- Public Sector
- Content
---
