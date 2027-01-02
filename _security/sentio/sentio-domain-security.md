---
api_specs:
- filename: sentio-ai-api-openapi.yml
  format: yaml
  label: Sentio AI API
  slug: sentio-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentio/openapi/sentio-ai-api-openapi.yml
- filename: sentio-alerts-api-openapi.yml
  format: yaml
  label: Sentio Alerts API
  slug: sentio-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentio/openapi/sentio-alerts-api-openapi.yml
- filename: sentio-data-api-openapi.yml
  format: yaml
  label: Sentio Data API
  slug: sentio-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentio/openapi/sentio-data-api-openapi.yml
- filename: sentio-debug-and-simulation-api-openapi.yml
  format: yaml
  label: Sentio Debug and Simulation API
  slug: sentio-debug-and-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentio/openapi/sentio-debug-and-simulation-api-openapi.yml
- filename: sentio-forks-api-openapi.yml
  format: yaml
  label: Sentio Forks API
  slug: sentio-forks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentio/openapi/sentio-forks-api-openapi.yml
- filename: sentio-move-api-openapi.yml
  format: yaml
  label: Sentio Move API
  slug: sentio-move-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentio/openapi/sentio-move-api-openapi.yml
- filename: sentio-price-api-openapi.yml
  format: yaml
  label: Sentio Price API
  slug: sentio-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentio/openapi/sentio-price-api-openapi.yml
- filename: sentio-prices-api-openapi.yml
  format: yaml
  label: Sentio Prices API
  slug: sentio-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentio/openapi/sentio-prices-api-openapi.yml
- filename: sentio-processor-api-openapi.yml
  format: yaml
  label: Sentio Processor API
  slug: sentio-processor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentio/openapi/sentio-processor-api-openapi.yml
- filename: sentio-processorext-api-openapi.yml
  format: yaml
  label: Sentio ProcessorExt API
  slug: sentio-processorext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentio/openapi/sentio-processorext-api-openapi.yml
- filename: sentio-web-api-openapi.yml
  format: yaml
  label: Sentio Web API
  slug: sentio-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentio/openapi/sentio-web-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sentio.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Feb 14 00:48:49 2027 GMT
  host: www.sentio.xyz
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 00:48:49 2027 GMT
  host: docs.sentio.xyz
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 00:48:49 2027 GMT
  host: api.sentio.xyz
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sentio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sentio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sentio
provider_slug: sentio
slug: sentio-domain-security
source_filename: sentio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sentio.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:48:49 2027 GMT\n  hsts: false\n- host: docs.sentio.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:48:49 2027 GMT\n  hsts: false\n- host: api.sentio.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:48:49 2027 GMT\n  hsts: null\ndomains:\n- domain: sentio.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sentio/security/sentio-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Web3
- Blockchain
- Observability
- Analytics
- Data
- Indexing
- Monitoring
- Developer Tools
- Cryptocurrency
---
