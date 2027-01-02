---
api_specs:
- filename: quandela-api-job-token-api-openapi.yml
  format: yaml
  label: Quandela Api - Job Token API
  slug: quandela-api-job-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandela/openapi/quandela-api-job-token-api-openapi.yml
- filename: quandela-api-perceval-job-api-openapi.yml
  format: yaml
  label: Quandela Api - Perceval Job API
  slug: quandela-api-perceval-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandela/openapi/quandela-api-perceval-job-api-openapi.yml
- filename: quandela-api-perceval-job-token-api-openapi.yml
  format: yaml
  label: Quandela Api - Perceval Job Token API
  slug: quandela-api-perceval-job-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandela/openapi/quandela-api-perceval-job-token-api-openapi.yml
- filename: quandela-qrng-api-openapi.yml
  format: yaml
  label: Quandela QRNG API
  slug: quandela-qrng-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandela/openapi/quandela-qrng-api-openapi.yml
- filename: quandela-quantumtoolbox-api-openapi.yml
  format: yaml
  label: Quandela Quantum Toolbox API
  slug: quandela-quantumtoolbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandela/openapi/quandela-quantumtoolbox-api-openapi.yml
- filename: quandela-health-api-openapi.yml
  format: yaml
  label: Quandela Health API
  slug: quandela-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandela/openapi/quandela-health-api-openapi.yml
- filename: quandela-openapi-json-api-openapi.yml
  format: yaml
  label: Quandela Openapi.json API
  slug: quandela-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandela/openapi/quandela-openapi-json-api-openapi.yml
- filename: quandela-qt-openapi-json-api-openapi.yml
  format: yaml
  label: Quandela Qt Openapi.json API
  slug: quandela-qt-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandela/openapi/quandela-qt-openapi-json-api-openapi.yml
- filename: quandela-quandela-cloud-api-api-openapi.yml
  format: yaml
  label: Quandela Quandela Cloud API
  slug: quandela-quandela-cloud-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandela/openapi/quandela-quandela-cloud-api-api-openapi.yml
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
  domain: quandela.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan  3 10:13:52 2027 GMT
  host: www.quandela.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 04:58:25 2027 GMT
  host: cloud.quandela.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 04:58:38 2027 GMT
  host: api.cloud.quandela.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Quandela Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quandela, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Quandela
provider_slug: quandela
slug: quandela-domain-security
source_filename: quandela-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.quandela.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 10:13:52 2027 GMT\n  hsts: false\n- host: cloud.quandela.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 04:58:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.cloud.quandela.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 04:58:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quandela.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n  \
  \  checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quandela/security/quandela-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Quantum Computing
- Photonic Quantum
- Photonics
- Single Photon Sources
- Quantum Hardware
- Quantum Cloud
- QPU
- Perceval
- Python SDK
- Quantum Random Number Generation
- Quantum Simulation
- Variational Quantum Algorithms
- Quantum Chemistry
- Graph Algorithms
- Job Orchestration
- Open Source
- France
---
