---
api_specs:
- filename: jediapps-com-openapi-generated.yml
  format: yaml
  label: Jedi Apps API
  slug: jediapps-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jediapps-com/openapi/_ae-authored/jediapps-com-openapi-generated.yml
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
  domain: jediapps.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 10:29:50 2027 GMT
  host: jediapps.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.jediapps.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Jedi Apps Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jedi Apps, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Jedi Apps
provider_slug: jediapps-com
slug: jediapps-com-domain-security
source_filename: jediapps-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jediapps.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:29:50 2027 GMT\n  hsts: false\n- host: api.jediapps.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: jediapps.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jediapps-com/security/jediapps-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Shopify
- E-Commerce
- Artificial Intelligence
- Collection
---
