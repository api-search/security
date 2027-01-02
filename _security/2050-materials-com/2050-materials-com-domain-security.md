---
api_specs:
- filename: 2050-materials-com-authentication-api-openapi.yml
  format: yaml
  label: 2050 Materials Authentication API
  slug: 2050-materials-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2050-materials-com/openapi/2050-materials-com-authentication-api-openapi.yml
- filename: 2050-materials-com-best-match-api-openapi.yml
  format: yaml
  label: 2050 Materials Best Match API
  slug: 2050-materials-com-best-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2050-materials-com/openapi/2050-materials-com-best-match-api-openapi.yml
- filename: 2050-materials-com-early-stage-carbon-estimation-api-openapi.yml
  format: yaml
  label: 2050 Materials Early-stage carbon estimation API
  slug: 2050-materials-com-early-stage-carbon-estimation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2050-materials-com/openapi/2050-materials-com-early-stage-carbon-estimation-api-openapi.yml
- filename: 2050-materials-com-materials-api-openapi.yml
  format: yaml
  label: 2050 Materials Materials API
  slug: 2050-materials-com-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2050-materials-com/openapi/2050-materials-com-materials-api-openapi.yml
- filename: 2050-materials-com-products-api-openapi.yml
  format: yaml
  label: 2050 Materials Products API
  slug: 2050-materials-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2050-materials-com/openapi/2050-materials-com-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 2050-materials.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 12 17:31:37 2027 GMT
  host: 2050-materials.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 2050 Materials Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 2050 Materials, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: 2050 Materials
provider_slug: 2050-materials-com
slug: 2050-materials-com-domain-security
source_filename: 2050-materials-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 2050-materials.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 17:31:37 2027 GMT\n  hsts: false\ndomains:\n- domain: 2050-materials.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/2050-materials-com/security/2050-materials-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Construction
- Embodied Carbon
- Sustainability
- Life Cycle Assessment
- EPD
- Building Materials
- Climate
---
