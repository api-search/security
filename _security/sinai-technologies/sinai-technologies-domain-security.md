---
api_specs:
- filename: sinai-technologies-baseline-forecasts-api-openapi.yml
  format: yaml
  label: Sinai Technologies Baseline forecasts API
  slug: sinai-technologies-baseline-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinai-technologies/openapi/sinai-technologies-baseline-forecasts-api-openapi.yml
- filename: sinai-technologies-carbon-accounting-api-openapi.yml
  format: yaml
  label: Sinai Technologies Carbon accounting API
  slug: sinai-technologies-carbon-accounting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinai-technologies/openapi/sinai-technologies-carbon-accounting-api-openapi.yml
- filename: sinai-technologies-organization-management-api-openapi.yml
  format: yaml
  label: Sinai Technologies Organization management API
  slug: sinai-technologies-organization-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinai-technologies/openapi/sinai-technologies-organization-management-api-openapi.yml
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
  domain: sinaitechnologies.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - slack
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sinai.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Feb  9 21:12:19 2027 GMT
  host: sinaitechnologies.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 08:07:19 2027 GMT
  host: docs.sinai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: api.sinai.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sinai Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sinai Technologies, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sinai Technologies
provider_slug: sinai-technologies
slug: sinai-technologies-domain-security
source_filename: sinai-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sinaitechnologies.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 21:12:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sinai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 08:07:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sinai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sinaitechnologies.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: sinai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sinai-technologies/security/sinai-technologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Carbon Management
- Carbon Accounting
- Emissions
- Sustainability
- ESG
- Decarbonization
- Climate
---
