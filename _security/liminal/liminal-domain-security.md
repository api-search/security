---
api_specs:
- filename: liminal-history-api-openapi.yml
  format: yaml
  label: Liminal History API
  slug: liminal-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liminal/openapi/liminal-history-api-openapi.yml
- filename: liminal-probe-config-api-openapi.yml
  format: yaml
  label: Liminal Probe Config API
  slug: liminal-probe-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liminal/openapi/liminal-probe-config-api-openapi.yml
- filename: liminal-service-levels-api-openapi.yml
  format: yaml
  label: Liminal Service Levels API
  slug: liminal-service-levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liminal/openapi/liminal-service-levels-api-openapi.yml
- filename: liminal-services-api-openapi.yml
  format: yaml
  label: Liminal Services API
  slug: liminal-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liminal/openapi/liminal-services-api-openapi.yml
- filename: liminal-thresholds-api-openapi.yml
  format: yaml
  label: Liminal Thresholds API
  slug: liminal-thresholds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liminal/openapi/liminal-thresholds-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: liminal.co
  spf: true
hosts:
- cert_expires: Feb  7 07:04:02 2027 GMT
  host: liminal.co
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Liminal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Liminal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Liminal
provider_slug: liminal
slug: liminal-domain-security
source_filename: liminal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: liminal.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 07:04:02 2027 GMT\n  hsts: false\ndomains:\n- domain: liminal.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/liminal/security/liminal-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Intelligence
- Data
- Analytics
- Fraud Prevention
---
