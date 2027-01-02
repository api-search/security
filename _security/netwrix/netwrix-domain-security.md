---
api_specs:
- filename: netwrix-data-api-openapi.yml
  format: yaml
  label: Netwrix Data API
  slug: netwrix-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netwrix/openapi/netwrix-data-api-openapi.yml
- filename: netwrix-oauth-api-openapi.yml
  format: yaml
  label: Netwrix OAuth API
  slug: netwrix-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netwrix/openapi/netwrix-oauth-api-openapi.yml
- filename: netwrix-token-api-openapi.yml
  format: yaml
  label: Netwrix Token API
  slug: netwrix-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netwrix/openapi/netwrix-token-api-openapi.yml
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
  domain: netwrix.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - miro
  - openai
  - slack
  - stripe
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: company.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  9 10:33:51 2027 GMT
  host: www.netwrix.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 29 23:59:59 2027 GMT
  host: docs.netwrix.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: accessgovernance.company.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Netwrix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Netwrix, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Netwrix
provider_slug: netwrix
slug: netwrix-domain-security
source_filename: netwrix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.netwrix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 10:33:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.netwrix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 23:59:59 2027 GMT\n  hsts: false\n- host: accessgovernance.company.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: netwrix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  - openai\n  - slack\n  - stripe\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ company.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netwrix/security/netwrix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Security
- Governance
- Compliance
- Privileged Access Management
---
