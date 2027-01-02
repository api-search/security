---
api_specs:
- filename: equipmentwatch-bulk-api-openapi.yml
  format: yaml
  label: Equipmentwatch Bulk API
  slug: equipmentwatch-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equipmentwatch/openapi/equipmentwatch-bulk-api-openapi.yml
- filename: equipmentwatch-cost-api-openapi.yml
  format: yaml
  label: Equipmentwatch Cost API
  slug: equipmentwatch-cost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equipmentwatch/openapi/equipmentwatch-cost-api-openapi.yml
- filename: equipmentwatch-rental-api-openapi.yml
  format: yaml
  label: Equipmentwatch Rental API
  slug: equipmentwatch-rental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equipmentwatch/openapi/equipmentwatch-rental-api-openapi.yml
- filename: equipmentwatch-specifications-api-openapi.yml
  format: yaml
  label: Equipmentwatch Specifications API
  slug: equipmentwatch-specifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equipmentwatch/openapi/equipmentwatch-specifications-api-openapi.yml
- filename: equipmentwatch-taxonomy-api-openapi.yml
  format: yaml
  label: Equipmentwatch Taxonomy API
  slug: equipmentwatch-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equipmentwatch/openapi/equipmentwatch-taxonomy-api-openapi.yml
- filename: equipmentwatch-values-api-openapi.yml
  format: yaml
  label: Equipmentwatch Values API
  slug: equipmentwatch-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equipmentwatch/openapi/equipmentwatch-values-api-openapi.yml
- filename: equipmentwatch-verification-api-openapi.yml
  format: yaml
  label: Equipmentwatch Verification API
  slug: equipmentwatch-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equipmentwatch/openapi/equipmentwatch-verification-api-openapi.yml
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
  domain: equipmentwatch.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: equipmentwatchapi.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 13:35:14 2027 GMT
  host: www.equipmentwatch.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 03:00:24 2027 GMT
  host: equipmentwatch.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: equipmentwatchapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Equipmentwatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Equipmentwatch, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Equipmentwatch
provider_slug: equipmentwatch
slug: equipmentwatch-domain-security
source_filename: equipmentwatch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.equipmentwatch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:35:14 2027 GMT\n  hsts: false\n- host: equipmentwatch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 03:00:24 2027 GMT\n  hsts: false\n- host: equipmentwatchapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: equipmentwatch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: equipmentwatchapi.com\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/equipmentwatch/security/equipmentwatch-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Construction
- Equipment
- Rental Rates
- Valuation
- Heavy Equipment
- Equipment Data
- Market Data
---
