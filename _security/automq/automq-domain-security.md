---
api_specs:
- filename: automq-ai-info-api-openapi.yml
  format: yaml
  label: AutoMQ Ai Info API
  slug: automq-ai-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automq/openapi/automq-ai-info-api-openapi.yml
- filename: automq-llms-full-txt-api-openapi.yml
  format: yaml
  label: AutoMQ Llms Full.txt API
  slug: automq-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automq/openapi/automq-llms-full-txt-api-openapi.yml
- filename: automq-llms-txt-api-openapi.yml
  format: yaml
  label: AutoMQ Llms.txt API
  slug: automq-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automq/openapi/automq-llms-txt-api-openapi.yml
- filename: automq-robots-txt-api-openapi.yml
  format: yaml
  label: AutoMQ Robots.txt API
  slug: automq-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automq/openapi/automq-robots-txt-api-openapi.yml
- filename: automq-well-known-api-openapi.yml
  format: yaml
  label: AutoMQ .well Known API
  slug: automq-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automq/openapi/automq-well-known-api-openapi.yml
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
  domain: automq.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 19:51:46 2027 GMT
  host: www.automq.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AutoMQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AutoMQ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AutoMQ
provider_slug: automq
slug: automq-domain-security
source_filename: automq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.automq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 19:51:46 2027 GMT\n  hsts: false\ndomains:\n- domain: automq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/automq/security/automq-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Kafka
- Streaming
- Event Streaming
- Object Storage
- Open Source
- Cloud
---
