---
api_specs:
- filename: star365-site-openapi-generated.yml
  format: yaml
  label: star365-site API
  slug: star365-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/star365-site/openapi/_ae-authored/star365-site-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: star365.site
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 07:10:26 2027 GMT
  host: star365.site
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 07:09:50 2027 GMT
  host: docs.star365.site
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: star365-site Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for star365-site, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: star365-site
provider_slug: star365-site
slug: star365-site-domain-security
source_filename: star365-site-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: star365.site\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 07:10:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.star365.site\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 07:09:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: star365.site\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/star365-site/security/star365-site-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Data
- Artificial Intelligence
- Finance
- Healthcare
---
