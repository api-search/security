---
api_specs:
- filename: alibaba-sentinel-authority-rules-api-openapi.yml
  format: yaml
  label: Alibaba Sentinel Authority Rules API
  slug: alibaba-sentinel-authority-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alibaba-sentinel/openapi/alibaba-sentinel-authority-rules-api-openapi.yml
- filename: alibaba-sentinel-degrade-rules-api-openapi.yml
  format: yaml
  label: Alibaba Sentinel Degrade Rules API
  slug: alibaba-sentinel-degrade-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alibaba-sentinel/openapi/alibaba-sentinel-degrade-rules-api-openapi.yml
- filename: alibaba-sentinel-flow-rules-api-openapi.yml
  format: yaml
  label: Alibaba Sentinel Flow Rules API
  slug: alibaba-sentinel-flow-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alibaba-sentinel/openapi/alibaba-sentinel-flow-rules-api-openapi.yml
- filename: alibaba-sentinel-system-rules-api-openapi.yml
  format: yaml
  label: Alibaba Sentinel System Rules API
  slug: alibaba-sentinel-system-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alibaba-sentinel/openapi/alibaba-sentinel-system-rules-api-openapi.yml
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
  domain: sentinelguard.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: sentinelguard.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Alibaba Sentinel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alibaba Sentinel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Alibaba Sentinel
provider_slug: alibaba-sentinel
slug: alibaba-sentinel-domain-security
source_filename: alibaba-sentinel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sentinelguard.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sentinelguard.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alibaba-sentinel/security/alibaba-sentinel-domain-security.yml
summary_line: TLSv1.2
tags:
- Alibaba
- Circuit Breaker
- Flow Control
- Java
- Microservices
- Rate Limiting
- Resilience
- Traffic Shaping
- Open Source
- Cloud-Native
- Spring Cloud
---
