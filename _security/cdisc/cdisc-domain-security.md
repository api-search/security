---
api_specs:
- filename: cdisc-adam-api-openapi.yml
  format: yaml
  label: cdisc ADaM API
  slug: cdisc-adam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdisc/openapi/cdisc-adam-api-openapi.yml
- filename: cdisc-biomedical-concepts-api-openapi.yml
  format: yaml
  label: cdisc Biomedical Concepts API
  slug: cdisc-biomedical-concepts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdisc/openapi/cdisc-biomedical-concepts-api-openapi.yml
- filename: cdisc-cdash-api-openapi.yml
  format: yaml
  label: cdisc CDASH API
  slug: cdisc-cdash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdisc/openapi/cdisc-cdash-api-openapi.yml
- filename: cdisc-products-api-openapi.yml
  format: yaml
  label: cdisc Products API
  slug: cdisc-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdisc/openapi/cdisc-products-api-openapi.yml
- filename: cdisc-sdtm-api-openapi.yml
  format: yaml
  label: cdisc SDTM API
  slug: cdisc-sdtm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdisc/openapi/cdisc-sdtm-api-openapi.yml
- filename: cdisc-terminology-api-openapi.yml
  format: yaml
  label: cdisc Terminology API
  slug: cdisc-terminology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdisc/openapi/cdisc-terminology-api-openapi.yml
- filename: cdisc-about-api-openapi.yml
  format: yaml
  label: Cdisc About API
  slug: cdisc-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdisc/openapi/cdisc-about-api-openapi.yml
- filename: cdisc-analysis-results-standards-ars-api-openapi.yml
  format: yaml
  label: Cdisc Analysis Results Standards (ARS) API
  slug: cdisc-analysis-results-standards-ars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdisc/openapi/cdisc-analysis-results-standards-ars-api-openapi.yml
- filename: cdisc-production-api-openapi.yml
  format: yaml
  label: Cdisc Production API
  slug: cdisc-production-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdisc/openapi/cdisc-production-api-openapi.yml
- filename: cdisc-studies-api-openapi.yml
  format: yaml
  label: Cdisc Studies API
  slug: cdisc-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdisc/openapi/cdisc-studies-api-openapi.yml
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
  domain: cdisc.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: swaggerhub.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 21:15:17 2027 GMT
  host: www.cdisc.org
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: library.cdisc.org
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: virtserver.swaggerhub.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cdisc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cdisc, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cdisc
provider_slug: cdisc
slug: cdisc-domain-security
source_filename: cdisc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cdisc.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 21:15:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: library.cdisc.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: virtserver.swaggerhub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cdisc.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: swaggerhub.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cdisc/security/cdisc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Clinical Trials
- Standards
- Life Sciences
- Pharma
- Healthcare
- Metadata
- Controlled Terminology
- Data Exchange
- Non-Profit
- Clinical Research
---
