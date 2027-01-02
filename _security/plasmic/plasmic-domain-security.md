---
api_specs:
- filename: plasmic-items-api-openapi.yml
  format: yaml
  label: Plasmic Items API
  slug: plasmic-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plasmic/openapi/plasmic-items-api-openapi.yml
- filename: plasmic-rows-api-openapi.yml
  format: yaml
  label: Plasmic Rows API
  slug: plasmic-rows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plasmic/openapi/plasmic-rows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: plasmic.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 09:03:45 2027 GMT
  host: www.plasmic.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 16:41:23 2027 GMT
  host: studio.plasmic.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 08:00:18 2027 GMT
  host: docs.plasmic.app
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
name: Plasmic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plasmic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Plasmic
provider_slug: plasmic
slug: plasmic-domain-security
source_filename: plasmic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.plasmic.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:03:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: studio.plasmic.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 16:41:23 2027 GMT\n  hsts: false\n- host: docs.plasmic.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 08:00:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: plasmic.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plasmic/security/plasmic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Visual Builder
- Headless CMS
- React
- Next.js
- Gatsby
- Low-Code
- Frontend
---
