---
api_specs:
- filename: academy-software-foundation-hosts-api-openapi.yml
  format: yaml
  label: Academy Software Foundation Hosts API
  slug: academy-software-foundation-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/academy-software-foundation/openapi/academy-software-foundation-hosts-api-openapi.yml
- filename: academy-software-foundation-jobs-api-openapi.yml
  format: yaml
  label: Academy Software Foundation Jobs API
  slug: academy-software-foundation-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/academy-software-foundation/openapi/academy-software-foundation-jobs-api-openapi.yml
- filename: academy-software-foundation-layers-api-openapi.yml
  format: yaml
  label: Academy Software Foundation Layers API
  slug: academy-software-foundation-layers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/academy-software-foundation/openapi/academy-software-foundation-layers-api-openapi.yml
- filename: academy-software-foundation-shows-api-openapi.yml
  format: yaml
  label: Academy Software Foundation Shows API
  slug: academy-software-foundation-shows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/academy-software-foundation/openapi/academy-software-foundation-shows-api-openapi.yml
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
  domain: aswf.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openexr.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 20:13:32 2027 GMT
  host: www.aswf.io
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 05:22:13 2027 GMT
  host: openexr.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 08:56:22 2027 GMT
  host: www.openvdb.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Academy Software Foundation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Academy Software Foundation, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Academy Software Foundation
provider_slug: academy-software-foundation
slug: academy-software-foundation-domain-security
source_filename: academy-software-foundation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aswf.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 20:13:32 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: openexr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 05:22:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.openvdb.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 08:56:22 2027 GMT\n  hsts: false\ndomains:\n- domain: aswf.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: openexr.com\n  dnssec: false\n \
  \ dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/academy-software-foundation/security/academy-software-foundation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Animation
- Color Management
- Film
- Linux Foundation
- Open Source
- Rendering
- Standards
- Visual Effects
- VFX
---
