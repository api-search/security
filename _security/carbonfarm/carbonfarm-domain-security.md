---
api_specs:
- filename: carbonfarm-assets-api-openapi.yml
  format: yaml
  label: CarbonFarm Assets API
  slug: carbonfarm-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonfarm/openapi/carbonfarm-assets-api-openapi.yml
- filename: carbonfarm-authentication-api-openapi.yml
  format: yaml
  label: CarbonFarm Authentication API
  slug: carbonfarm-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonfarm/openapi/carbonfarm-authentication-api-openapi.yml
- filename: carbonfarm-files-api-openapi.yml
  format: yaml
  label: CarbonFarm Files API
  slug: carbonfarm-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonfarm/openapi/carbonfarm-files-api-openapi.yml
- filename: carbonfarm-items-api-openapi.yml
  format: yaml
  label: CarbonFarm Items API
  slug: carbonfarm-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonfarm/openapi/carbonfarm-items-api-openapi.yml
- filename: carbonfarm-itemspost-api-openapi.yml
  format: yaml
  label: CarbonFarm Items Post API
  slug: carbonfarm-itemspost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonfarm/openapi/carbonfarm-itemspost-api-openapi.yml
- filename: carbonfarm-server-api-openapi.yml
  format: yaml
  label: CarbonFarm Server API
  slug: carbonfarm-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonfarm/openapi/carbonfarm-server-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: carbonfarm.tech
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: carbonfarm.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  2 03:23:02 2027 GMT
  host: www.carbonfarm.tech
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 08:25:28 2027 GMT
  host: cms.int.carbonfarm.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CarbonFarm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CarbonFarm, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: CarbonFarm
provider_slug: carbonfarm
slug: carbonfarm-domain-security
source_filename: carbonfarm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.carbonfarm.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:23:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: cms.int.carbonfarm.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 08:25:28 2027 GMT\n  hsts: null\ndomains:\n- domain: carbonfarm.tech\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: carbonfarm.app\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/carbonfarm/security/carbonfarm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Climate Tech
- Carbon Credits
- Agriculture
- MRV
- Satellite Imagery
- Remote Sensing
- Machine Learning
- Sustainability
- Content Management
---
