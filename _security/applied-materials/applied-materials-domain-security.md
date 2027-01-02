---
api_specs:
- filename: applied-materials-equipment-api-openapi.yml
  format: yaml
  label: Applied Materials Equipment API
  slug: applied-materials-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applied-materials/openapi/applied-materials-equipment-api-openapi.yml
- filename: applied-materials-maintenance-api-openapi.yml
  format: yaml
  label: Applied Materials Maintenance API
  slug: applied-materials-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applied-materials/openapi/applied-materials-maintenance-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: appliedsmartfactory.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: applied-materials.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 20:08:07 2027 GMT
  host: appliedsmartfactory.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.applied-materials.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Applied Materials Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Applied Materials, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Applied Materials
provider_slug: applied-materials
slug: applied-materials-domain-security
source_filename: applied-materials-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appliedsmartfactory.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 20:08:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.applied-materials.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: appliedsmartfactory.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: applied-materials.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/applied-materials/security/applied-materials-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Semiconductors
- Manufacturing
- Equipment
- Fab Operations
- Materials Engineering
- Fortune 500
---
