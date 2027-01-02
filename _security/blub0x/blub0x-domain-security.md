---
api_specs:
- filename: blub0x-enage-api-openapi.yml
  format: yaml
  label: Blub0x Enage API
  slug: blub0x-enage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blub0x/openapi/blub0x-enage-api-openapi.yml
- filename: blub0x-engage-api-openapi.yml
  format: yaml
  label: Blub0x Engage API
  slug: blub0x-engage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blub0x/openapi/blub0x-engage-api-openapi.yml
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
  domain: blub0x.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: windows.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 00:07:49 2027 GMT
  host: www.blub0x.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 18 08:17:37 2027 GMT
  host: bluinfo.z13.web.core.windows.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Blub0x Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blub0x, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Blub0x
provider_slug: blub0x
slug: blub0x-domain-security
source_filename: blub0x-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.blub0x.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 00:07:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: bluinfo.z13.web.core.windows.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 08:17:37 2027 GMT\n  hsts: false\ndomains:\n- domain: blub0x.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: windows.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blub0x/security/blub0x-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Physical Security
- Cloud Security
- Access Control
- Elevator Management
- Artificial Intelligence
---
