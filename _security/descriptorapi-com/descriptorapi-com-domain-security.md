---
api_specs:
- filename: descriptorapi-com-reference-api-openapi.yml
  format: yaml
  label: DescriptorAPI Reference API
  slug: descriptorapi-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descriptorapi-com/openapi/descriptorapi-com-reference-api-openapi.yml
- filename: descriptorapi-com-enrichment-api-openapi.yml
  format: yaml
  label: DescriptorAPI Enrichment API
  slug: descriptorapi-com-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descriptorapi-com/openapi/descriptorapi-com-enrichment-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: descriptorapi.com
  spf: true
hosts:
- cert_expires: Jan 10 18:13:47 2027 GMT
  host: descriptorapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 10 18:13:47 2027 GMT
  host: api.descriptorapi.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DescriptorAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DescriptorAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DescriptorAPI
provider_slug: descriptorapi-com
slug: descriptorapi-com-domain-security
source_filename: descriptorapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: descriptorapi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 18:13:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.descriptorapi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 18:13:47 2027 GMT\n  hsts: false\ndomains:\n- domain: descriptorapi.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/descriptorapi-com/security/descriptorapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Merchant Enrichment
- Payments
- Data Enrichment
- Financial Services
---
