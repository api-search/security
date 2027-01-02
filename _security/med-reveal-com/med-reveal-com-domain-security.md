---
api_specs:
- filename: med-reveal-com-benchmarking-api-api-openapi.yml
  format: yaml
  label: MedReveal Benchmarking API
  slug: med-reveal-com-benchmarking-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/med-reveal-com/openapi/med-reveal-com-benchmarking-api-api-openapi.yml
- filename: med-reveal-com-health-api-openapi.yml
  format: yaml
  label: MedReveal Health API
  slug: med-reveal-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/med-reveal-com/openapi/med-reveal-com-health-api-openapi.yml
- filename: med-reveal-com-market-api-api-openapi.yml
  format: yaml
  label: MedReveal Market API
  slug: med-reveal-com-market-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/med-reveal-com/openapi/med-reveal-com-market-api-api-openapi.yml
- filename: med-reveal-com-npi-api-api-openapi.yml
  format: yaml
  label: MedReveal Npi API
  slug: med-reveal-com-npi-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/med-reveal-com/openapi/med-reveal-com-npi-api-api-openapi.yml
- filename: med-reveal-com-provider-api-api-openapi.yml
  format: yaml
  label: MedReveal Provider API
  slug: med-reveal-com-provider-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/med-reveal-com/openapi/med-reveal-com-provider-api-api-openapi.yml
- filename: med-reveal-com-taxonomy-api-api-openapi.yml
  format: yaml
  label: MedReveal Taxonomy API
  slug: med-reveal-com-taxonomy-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/med-reveal-com/openapi/med-reveal-com-taxonomy-api-api-openapi.yml
- filename: med-reveal-com-tin-api-api-openapi.yml
  format: yaml
  label: MedReveal Tin API
  slug: med-reveal-com-tin-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/med-reveal-com/openapi/med-reveal-com-tin-api-api-openapi.yml
- filename: med-reveal-com-usage-api-api-openapi.yml
  format: yaml
  label: MedReveal Usage API
  slug: med-reveal-com-usage-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/med-reveal-com/openapi/med-reveal-com-usage-api-api-openapi.yml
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
  domain: med-reveal.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: www.med-reveal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: med-reveal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: api.med-reveal.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MedReveal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MedReveal, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MedReveal
provider_slug: med-reveal-com
slug: med-reveal-com-domain-security
source_filename: med-reveal-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.med-reveal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: med-reveal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.med-reveal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: med-reveal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/med-reveal-com/security/med-reveal-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Pricing
- Data Analytics
- MCP
---
