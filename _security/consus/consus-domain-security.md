---
api_specs:
- filename: consus-inference-api-openapi.yml
  format: yaml
  label: Consus Inference API
  slug: consus-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consus/openapi/consus-inference-api-openapi.yml
- filename: consus-management-api-openapi.yml
  format: yaml
  label: Consus Management API
  slug: consus-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consus/openapi/consus-management-api-openapi.yml
- filename: consus-models-api-openapi.yml
  format: yaml
  label: Consus Models API
  slug: consus-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consus/openapi/consus-models-api-openapi.yml
- filename: consus-system-api-openapi.yml
  format: yaml
  label: Consus System API
  slug: consus-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consus/openapi/consus-system-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: consus.io
  spf: true
hosts:
- cert_expires: Feb  7 07:58:15 2027 GMT
  host: www.consus.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Consus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Consus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Consus
provider_slug: consus
slug: consus-domain-security
source_filename: consus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.consus.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 07:58:15 2027 GMT\n  hsts: false\ndomains:\n- domain: consus.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/consus/security/consus-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Artificial Intelligence
- Security
- Government
- Compliance
- Defense
---
