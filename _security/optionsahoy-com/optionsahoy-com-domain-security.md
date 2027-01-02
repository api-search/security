---
api_specs:
- filename: optionsahoy-com-concentration-api-openapi.yml
  format: yaml
  label: OptionsAhoy Concentration API
  slug: optionsahoy-com-concentration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optionsahoy-com/openapi/optionsahoy-com-concentration-api-openapi.yml
- filename: optionsahoy-com-discovery-api-openapi.yml
  format: yaml
  label: OptionsAhoy Discovery API
  slug: optionsahoy-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optionsahoy-com/openapi/optionsahoy-com-discovery-api-openapi.yml
- filename: optionsahoy-com-equityfunding-api-openapi.yml
  format: yaml
  label: OptionsAhoy Equity Funding API
  slug: optionsahoy-com-equityfunding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optionsahoy-com/openapi/optionsahoy-com-equityfunding-api-openapi.yml
- filename: optionsahoy-com-hedging-api-openapi.yml
  format: yaml
  label: OptionsAhoy Hedging API
  slug: optionsahoy-com-hedging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optionsahoy-com/openapi/optionsahoy-com-hedging-api-openapi.yml
- filename: optionsahoy-com-iso-api-openapi.yml
  format: yaml
  label: OptionsAhoy ISO API
  slug: optionsahoy-com-iso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optionsahoy-com/openapi/optionsahoy-com-iso-api-openapi.yml
- filename: optionsahoy-com-nso-api-openapi.yml
  format: yaml
  label: OptionsAhoy NSO API
  slug: optionsahoy-com-nso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optionsahoy-com/openapi/optionsahoy-com-nso-api-openapi.yml
- filename: optionsahoy-com-qsbs-api-openapi.yml
  format: yaml
  label: OptionsAhoy QSBS API
  slug: optionsahoy-com-qsbs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optionsahoy-com/openapi/optionsahoy-com-qsbs-api-openapi.yml
- filename: optionsahoy-com-rsu-api-openapi.yml
  format: yaml
  label: OptionsAhoy RSU API
  slug: optionsahoy-com-rsu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optionsahoy-com/openapi/optionsahoy-com-rsu-api-openapi.yml
- filename: optionsahoy-com-rsulotoptimize-api-openapi.yml
  format: yaml
  label: OptionsAhoy Rsu Lot Optimize API
  slug: optionsahoy-com-rsulotoptimize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optionsahoy-com/openapi/optionsahoy-com-rsulotoptimize-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: optionsahoy.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 17:26:03 2027 GMT
  host: optionsahoy.com
  hsts: true
  hsts_max_age: 63072000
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
name: OptionsAhoy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OptionsAhoy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: OptionsAhoy
provider_slug: optionsahoy-com
slug: optionsahoy-com-domain-security
source_filename: optionsahoy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: optionsahoy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 17:26:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: optionsahoy.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/optionsahoy-com/security/optionsahoy-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Equity Compensation
- Tax
- Stock Options
- Financial Planning
- Personal Finance
- Fintech
- Calculators
- MCP
- A2A
- Agent-Native
- United States
---
