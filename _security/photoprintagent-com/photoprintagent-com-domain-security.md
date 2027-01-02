---
api_specs:
- filename: photoprintagent-com-openapi-generated.yml
  format: yaml
  label: PhotoPrintAgent API
  slug: photoprintagent-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoprintagent-com/openapi/_ae-authored/photoprintagent-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: photoprintagent.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 19:42:30 2027 GMT
  host: photoprintagent.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PhotoPrintAgent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PhotoPrintAgent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PhotoPrintAgent
provider_slug: photoprintagent-com
slug: photoprintagent-com-domain-security
source_filename: photoprintagent-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: photoprintagent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 19:42:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: photoprintagent.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/photoprintagent-com/security/photoprintagent-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- PhotoPrint
- ECommerce
- API
- Printing
---
