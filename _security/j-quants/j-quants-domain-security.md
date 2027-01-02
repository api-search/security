---
api_specs:
- filename: j-quants-derivatives-api-openapi.yml
  format: yaml
  label: J-Quants Derivatives API
  slug: j-quants-derivatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/j-quants/openapi/j-quants-derivatives-api-openapi.yml
- filename: j-quants-equities-api-openapi.yml
  format: yaml
  label: J-Quants Equities API
  slug: j-quants-equities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/j-quants/openapi/j-quants-equities-api-openapi.yml
- filename: j-quants-fins-api-openapi.yml
  format: yaml
  label: J-Quants Fins API
  slug: j-quants-fins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/j-quants/openapi/j-quants-fins-api-openapi.yml
- filename: j-quants-indices-api-openapi.yml
  format: yaml
  label: J-Quants Indices API
  slug: j-quants-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/j-quants/openapi/j-quants-indices-api-openapi.yml
- filename: j-quants-listed-api-openapi.yml
  format: yaml
  label: J-Quants Listed API
  slug: j-quants-listed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/j-quants/openapi/j-quants-listed-api-openapi.yml
- filename: j-quants-markets-api-openapi.yml
  format: yaml
  label: J-Quants Markets API
  slug: j-quants-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/j-quants/openapi/j-quants-markets-api-openapi.yml
- filename: j-quants-option-api-openapi.yml
  format: yaml
  label: J-Quants Option API
  slug: j-quants-option-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/j-quants/openapi/j-quants-option-api-openapi.yml
- filename: j-quants-prices-api-openapi.yml
  format: yaml
  label: J-Quants Prices API
  slug: j-quants-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/j-quants/openapi/j-quants-prices-api-openapi.yml
- filename: j-quants-token-api-openapi.yml
  format: yaml
  label: J-Quants Token API
  slug: j-quants-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/j-quants/openapi/j-quants-token-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jpx-jquants.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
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
  domain: jquants.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 26 02:58:16 2027 GMT
  host: jpx-jquants.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 16 00:45:02 2027 GMT
  host: api.jquants.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: J-Quants Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for J-Quants, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: J-Quants
provider_slug: j-quants
slug: j-quants-domain-security
source_filename: j-quants-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jpx-jquants.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 02:58:16 2027 GMT\n  hsts: null\n- host: api.jquants.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 00:45:02 2027 GMT\n  hsts: null\ndomains:\n- domain: jpx-jquants.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: jquants.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/j-quants/security/j-quants-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Financial Data
- Investment
- Japan
- Stock Market
- Data Platform
---
