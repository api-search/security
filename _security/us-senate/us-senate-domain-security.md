---
api_specs:
- filename: us-senate-clients-api-openapi.yml
  format: yaml
  label: US Senate Clients API
  slug: us-senate-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-senate/openapi/us-senate-clients-api-openapi.yml
- filename: us-senate-constants-api-openapi.yml
  format: yaml
  label: US Senate Constants API
  slug: us-senate-constants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-senate/openapi/us-senate-constants-api-openapi.yml
- filename: us-senate-contributions-api-openapi.yml
  format: yaml
  label: US Senate Contributions API
  slug: us-senate-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-senate/openapi/us-senate-contributions-api-openapi.yml
- filename: us-senate-filings-api-openapi.yml
  format: yaml
  label: US Senate Filings API
  slug: us-senate-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-senate/openapi/us-senate-filings-api-openapi.yml
- filename: us-senate-lobbyists-api-openapi.yml
  format: yaml
  label: US Senate Lobbyists API
  slug: us-senate-lobbyists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-senate/openapi/us-senate-lobbyists-api-openapi.yml
- filename: us-senate-registrants-api-openapi.yml
  format: yaml
  label: US Senate Registrants API
  slug: us-senate-registrants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-senate/openapi/us-senate-registrants-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "symantec.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: senate.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - openai
hosts:
- host: lda.senate.gov
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: US Senate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for US Senate, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: US Senate
provider_slug: us-senate
slug: us-senate-domain-security
source_filename: us-senate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lda.senate.gov\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: senate.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"symantec.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - openai\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/us-senate/security/us-senate-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Federal Government
- Lobbying
- Government Transparency
- Campaign Finance
- Open Data
---
