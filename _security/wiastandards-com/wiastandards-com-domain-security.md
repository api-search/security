---
api_specs:
- filename: wiastandards-com-domains-api-openapi.yml
  format: yaml
  label: wiastandards-com Domains API
  slug: wiastandards-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiastandards-com/openapi/wiastandards-com-domains-api-openapi.yml
- filename: wiastandards-com-keys-api-openapi.yml
  format: yaml
  label: wiastandards-com Keys API
  slug: wiastandards-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiastandards-com/openapi/wiastandards-com-keys-api-openapi.yml
- filename: wiastandards-com-standards-api-openapi.yml
  format: yaml
  label: wiastandards-com Standards API
  slug: wiastandards-com-standards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiastandards-com/openapi/wiastandards-com-standards-api-openapi.yml
- filename: wiastandards-com-usage-api-openapi.yml
  format: yaml
  label: wiastandards-com Usage API
  slug: wiastandards-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiastandards-com/openapi/wiastandards-com-usage-api-openapi.yml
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
  domain: wiastandards.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 03:15:14 2027 GMT
  host: wiastandards.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 03:15:14 2027 GMT
  host: bci.wiastandards.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: wiastandards-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for wiastandards-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: wiastandards-com
provider_slug: wiastandards-com
slug: wiastandards-com-domain-security
source_filename: wiastandards-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wiastandards.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:15:14 2027 GMT\n  hsts: false\n- host: bci.wiastandards.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:15:14 2027 GMT\n  hsts: false\ndomains:\n- domain: wiastandards.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wiastandards-com/security/wiastandards-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Standards
- Certification
- Interoperability
- Digital Twin
- Data Exchange
---
