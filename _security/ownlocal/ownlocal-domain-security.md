---
api_specs:
- filename: ownlocal-ads-api-openapi.yml
  format: yaml
  label: OwnLocal Ads API
  slug: ownlocal-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownlocal/openapi/ownlocal-ads-api-openapi.yml
- filename: ownlocal-businesses-api-openapi.yml
  format: yaml
  label: OwnLocal Businesses API
  slug: ownlocal-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownlocal/openapi/ownlocal-businesses-api-openapi.yml
- filename: ownlocal-categories-api-openapi.yml
  format: yaml
  label: OwnLocal Categories API
  slug: ownlocal-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownlocal/openapi/ownlocal-categories-api-openapi.yml
- filename: ownlocal-reports-data-api-api-openapi.yml
  format: yaml
  label: OwnLocal Reports Data API
  slug: ownlocal-reports-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ownlocal/openapi/ownlocal-reports-data-api-api-openapi.yml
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
  domain: ownlocal.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 04:23:26 2027 GMT
  host: ownlocal.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 10:16:19 2027 GMT
  host: api.docs.ownlocal.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 12:34:58 2027 GMT
  host: admin.austin.ownlocal.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OwnLocal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OwnLocal, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OwnLocal
provider_slug: ownlocal
slug: ownlocal-domain-security
source_filename: ownlocal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ownlocal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 04:23:26 2027 GMT\n  hsts: false\n- host: api.docs.ownlocal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 10:16:19 2027 GMT\n  hsts: false\n- host: admin.austin.ownlocal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:34:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ownlocal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ownlocal/security/ownlocal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Advertising
- Local Media
- Digital Advertising
- Marketing
- Newspapers
- AdTech
- Print to Digital
- Business Listings
- Local Business Data
- Ad Reporting
- Publishers
---
