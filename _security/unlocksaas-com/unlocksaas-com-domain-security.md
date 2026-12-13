---
api_specs:
- filename: unlocksaas-com-dataset-api-openapi.yml
  format: yaml
  label: Unlock SaaS Dataset API
  slug: unlocksaas-com-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlocksaas-com/openapi/unlocksaas-com-dataset-api-openapi.yml
- filename: unlocksaas-com-diagnostic-api-openapi.yml
  format: yaml
  label: Unlock SaaS Diagnostic API
  slug: unlocksaas-com-diagnostic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlocksaas-com/openapi/unlocksaas-com-diagnostic-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: unlocksaas.com
  spf: true
hosts:
- cert_expires: Feb 18 11:59:12 2027 GMT
  host: unlocksaas.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Unlock SaaS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unlock SaaS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Unlock SaaS
provider_slug: unlocksaas-com
slug: unlocksaas-com-domain-security
source_filename: unlocksaas-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unlocksaas.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 11:59:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: unlocksaas.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unlocksaas-com/security/unlocksaas-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Software-as-a-Service
- Startups
- Playbooks
- Customer Acquisition
- Founders
---
