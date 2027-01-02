---
api_specs:
- filename: apiaddicts-configuration-api-openapi.yml
  format: yaml
  label: apIAddicts Configuration API
  slug: apiaddicts-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiaddicts/openapi/apiaddicts-configuration-api-openapi.yml
- filename: apiaddicts-generator-api-openapi.yml
  format: yaml
  label: apIAddicts Generator API
  slug: apiaddicts-generator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiaddicts/openapi/apiaddicts-generator-api-openapi.yml
- filename: apiaddicts-soapui-api-openapi.yml
  format: yaml
  label: apIAddicts Soap UI API
  slug: apiaddicts-soapui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiaddicts/openapi/apiaddicts-soapui-api-openapi.yml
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
  domain: apiaddicts.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 06:51:35 2027 GMT
  host: www.apiaddicts.org
  hsts: null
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: apIAddicts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for apIAddicts, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: apIAddicts
provider_slug: apiaddicts
slug: apiaddicts-domain-security
source_filename: apiaddicts-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apiaddicts.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 06:51:35 2027 GMT\n  hsts: null\ndomains:\n- domain: apiaddicts.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apiaddicts/security/apiaddicts-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Non-Profit
- Community
- API Training
- Certification
- Event
- Open Source
- API Governance
- Spectral
- MCP
---
