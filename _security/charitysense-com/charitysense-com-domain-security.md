---
api_specs:
- filename: charitysense-com-dataset-api-openapi.yml
  format: yaml
  label: CharitySense Dataset API
  slug: charitysense-com-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charitysense-com/openapi/charitysense-com-dataset-api-openapi.yml
- filename: charitysense-com-discovery-api-openapi.yml
  format: yaml
  label: CharitySense Discovery API
  slug: charitysense-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charitysense-com/openapi/charitysense-com-discovery-api-openapi.yml
- filename: charitysense-com-profiles-api-openapi.yml
  format: yaml
  label: CharitySense Profiles API
  slug: charitysense-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charitysense-com/openapi/charitysense-com-profiles-api-openapi.yml
- filename: charitysense-com-usage-api-openapi.yml
  format: yaml
  label: CharitySense Usage API
  slug: charitysense-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charitysense-com/openapi/charitysense-com-usage-api-openapi.yml
- filename: charitysense-com-assistant-api-openapi.yml
  format: yaml
  label: CharitySense Assistant API
  slug: charitysense-com-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charitysense-com/openapi/charitysense-com-assistant-api-openapi.yml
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
  domain: charitysense.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 17:15:54 2027 GMT
  host: charitysense.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  6 17:15:54 2027 GMT
  host: data.charitysense.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CharitySense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CharitySense, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CharitySense
provider_slug: charitysense-com
slug: charitysense-com-domain-security
source_filename: charitysense-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: charitysense.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 17:15:54 2027 GMT\n  hsts: false\n- host: data.charitysense.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 17:15:54 2027 GMT\n  hsts: false\ndomains:\n- domain: charitysense.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/charitysense-com/security/charitysense-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Non-Profit
- Charities
- Due Diligence
- IRS Form 990
- Donor Research
- Grants
- Philanthropy
- Open Data
- Agents
- A2A
- Impact Verification
- Edge AI
- United States
- Company
---
