---
api_specs:
- filename: cartoncloud-openapi-generated.yml
  format: yaml
  label: CartonCloud API
  slug: cartoncloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cartoncloud/openapi/_ae-authored/cartoncloud-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cartoncloud.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - microsoft
hosts:
- cert_expires: Feb 12 10:24:43 2027 GMT
  host: cartoncloud.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 10:33:19 2027 GMT
  host: api-docs.cartoncloud.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 28 00:03:13 2027 GMT
  host: api.cartoncloud.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CartonCloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CartonCloud, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CartonCloud
provider_slug: cartoncloud
slug: cartoncloud-domain-security
source_filename: cartoncloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cartoncloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 10:24:43 2027 GMT\n  hsts: false\n- host: api-docs.cartoncloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 10:33:19 2027 GMT\n  hsts: false\n- host: api.cartoncloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 00:03:13 2027 GMT\n  hsts: null\ndomains:\n- domain: cartoncloud.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cartoncloud/security/cartoncloud-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Logistics
- Software
- Warehouse Management
- Transportation
- Cloud
---
