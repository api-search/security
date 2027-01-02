---
api_specs:
- filename: aemc-glossary-api-openapi.yml
  format: yaml
  label: Australian Energy Market Commission Glossary API
  slug: aemc-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aemc/openapi/aemc-glossary-api-openapi.yml
- filename: aemc-rule-content-api-openapi.yml
  format: yaml
  label: Australian Energy Market Commission Rule Content API
  slug: aemc-rule-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aemc/openapi/aemc-rule-content-api-openapi.yml
- filename: aemc-rule-versions-api-openapi.yml
  format: yaml
  label: Australian Energy Market Commission Rule Versions API
  slug: aemc-rule-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aemc/openapi/aemc-rule-versions-api-openapi.yml
- filename: aemc-search-api-openapi.yml
  format: yaml
  label: Australian Energy Market Commission Search API
  slug: aemc-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aemc/openapi/aemc-search-api-openapi.yml
- filename: aemc-settings-api-openapi.yml
  format: yaml
  label: Australian Energy Market Commission Settings API
  slug: aemc-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aemc/openapi/aemc-settings-api-openapi.yml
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
  domain: aemc.gov.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: www.aemc.gov.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: energy-rules.aemc.gov.au
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Australian Energy Market Commission Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Australian Energy Market Commission, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Australian Energy Market Commission
provider_slug: aemc
slug: aemc-domain-security
source_filename: aemc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aemc.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: null\n- host: energy-rules.aemc.gov.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: aemc.gov.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aemc/security/aemc-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Australia
- Energy Markets
- Electricity
- Gas
- Utilities
- Regulations
- Smart Metering
- Consumer Data Right
- Government
- Legal
- Rules
---
