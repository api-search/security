---
api_specs:
- filename: benchmark-minerals-anodes-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Anodes API
  slug: benchmark-minerals-anodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-anodes-api-openapi.yml
- filename: benchmark-minerals-black-mass-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Black Mass API
  slug: benchmark-minerals-black-mass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-black-mass-api-openapi.yml
- filename: benchmark-minerals-cathodes-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Cathodes API
  slug: benchmark-minerals-cathodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-cathodes-api-openapi.yml
- filename: benchmark-minerals-cobalt-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Cobalt API
  slug: benchmark-minerals-cobalt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-cobalt-api-openapi.yml
- filename: benchmark-minerals-electrolyte-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Electrolyte API
  slug: benchmark-minerals-electrolyte-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-electrolyte-api-openapi.yml
- filename: benchmark-minerals-lithium-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Lithium API
  slug: benchmark-minerals-lithium-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-lithium-api-openapi.yml
- filename: benchmark-minerals-lithium-ion-battery-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Lithium ion Battery API
  slug: benchmark-minerals-lithium-ion-battery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-lithium-ion-battery-api-openapi.yml
- filename: benchmark-minerals-lithium-ion-battery-raw-material-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Lithium ion Battery Raw Material API
  slug: benchmark-minerals-lithium-ion-battery-raw-material-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-lithium-ion-battery-raw-material-api-openapi.yml
- filename: benchmark-minerals-manganese-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Manganese API
  slug: benchmark-minerals-manganese-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-manganese-api-openapi.yml
- filename: benchmark-minerals-natural-graphite-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Natural Graphite API
  slug: benchmark-minerals-natural-graphite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-natural-graphite-api-openapi.yml
- filename: benchmark-minerals-nickel-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Nickel API
  slug: benchmark-minerals-nickel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-nickel-api-openapi.yml
- filename: benchmark-minerals-rare-earths-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Rare Earths API
  slug: benchmark-minerals-rare-earths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-rare-earths-api-openapi.yml
- filename: benchmark-minerals-spotlight-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Spotlight API
  slug: benchmark-minerals-spotlight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-spotlight-api-openapi.yml
- filename: benchmark-minerals-synthetic-graphite-api-openapi.yml
  format: yaml
  label: Benchmark Minerals Synthetic Graphite API
  slug: benchmark-minerals-synthetic-graphite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchmark-minerals/openapi/benchmark-minerals-synthetic-graphite-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: benchmarkminerals.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 23 07:23:09 2027 GMT
  host: www.benchmarkminerals.com
  hsts: false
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
- cert_expires: Jan 29 19:37:10 2027 GMT
  host: api.benchmarkminerals.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Benchmark Minerals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Benchmark Minerals, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Benchmark Minerals
provider_slug: benchmark-minerals
slug: benchmark-minerals-domain-security
source_filename: benchmark-minerals-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.benchmarkminerals.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 07:23:09 2027 GMT\n  hsts: false\n- host: api.benchmarkminerals.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 19:37:10 2027 GMT\n  hsts: null\ndomains:\n- domain: benchmarkminerals.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/benchmark-minerals/security/benchmark-minerals-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Batteries
- Cobalt
- Critical Minerals
- Electric Vehicles
- Energy Transition
- Graphite
- Lithium
- Lithium-Ion
- Market Intelligence
- Mining
- Nickel
- Price Reporting
- Rare Earths
- Supply Chain
---
