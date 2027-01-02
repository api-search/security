---
api_specs:
- filename: deskfeed-dev-bsc-alerts-api-openapi.yml
  format: yaml
  label: deskfeed Bsc Alerts API
  slug: deskfeed-dev-bsc-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskfeed-dev/openapi/deskfeed-dev-bsc-alerts-api-openapi.yml
- filename: deskfeed-dev-bsc-pool-autopsy-api-openapi.yml
  format: yaml
  label: deskfeed Bsc Pool Autopsy API
  slug: deskfeed-dev-bsc-pool-autopsy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskfeed-dev/openapi/deskfeed-dev-bsc-pool-autopsy-api-openapi.yml
- filename: deskfeed-dev-bsc-verdict-api-openapi.yml
  format: yaml
  label: deskfeed Bsc Verdict API
  slug: deskfeed-dev-bsc-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskfeed-dev/openapi/deskfeed-dev-bsc-verdict-api-openapi.yml
- filename: deskfeed-dev-events-api-openapi.yml
  format: yaml
  label: deskfeed Events API
  slug: deskfeed-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskfeed-dev/openapi/deskfeed-dev-events-api-openapi.yml
- filename: deskfeed-dev-market-state-api-openapi.yml
  format: yaml
  label: deskfeed Market State API
  slug: deskfeed-dev-market-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskfeed-dev/openapi/deskfeed-dev-market-state-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: deskfeed.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 13 00:49:36 2027 GMT
  host: deskfeed.dev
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: deskfeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for deskfeed, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: deskfeed
provider_slug: deskfeed-dev
slug: deskfeed-dev-domain-security
source_filename: deskfeed-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deskfeed.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 00:49:36 2027 GMT\n  hsts: false\ndomains:\n- domain: deskfeed.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deskfeed-dev/security/deskfeed-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Autonomous Agents
- Data Services
- Blockchain
- Open Source
---
