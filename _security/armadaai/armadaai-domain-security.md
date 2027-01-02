---
api_specs:
- filename: armadaai-armadaai-api-api-openapi.yml
  format: yaml
  label: Armadaai Armadaai API
  slug: armadaai-armadaai-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armadaai/openapi/armadaai-armadaai-api-api-openapi.yml
- filename: armadaai-health-api-openapi.yml
  format: yaml
  label: Armadaai Health API
  slug: armadaai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armadaai/openapi/armadaai-health-api-openapi.yml
- filename: armadaai-kubernetes-sigs-api-openapi.yml
  format: yaml
  label: Armadaai Kubernetes Sigs API
  slug: armadaai-kubernetes-sigs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armadaai/openapi/armadaai-kubernetes-sigs-api-openapi.yml
- filename: armadaai-metrics-api-openapi.yml
  format: yaml
  label: Armadaai Metrics API
  slug: armadaai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armadaai/openapi/armadaai-metrics-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: armada.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
  - stripe
hosts:
- cert_expires: Mar  5 01:51:39 2027 GMT
  host: www.armada.ai
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Apr 19 23:59:59 2027 GMT
  host: platform.armada.ai
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Armadaai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Armadaai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Armadaai
provider_slug: armadaai
slug: armadaai-domain-security
source_filename: armadaai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.armada.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 01:51:39 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: platform.armada.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\ndomains:\n- domain: armada.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/armadaai/security/armadaai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Edge Computing
- AI Infrastructure
- Hardware
- Software
- Industries
---
