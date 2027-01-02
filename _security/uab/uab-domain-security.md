---
api_specs:
- filename: uab-oai-pmh-api-openapi.yml
  format: yaml
  label: Autonomous University of Barcelona OAI PMH API
  slug: uab-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uab/openapi/uab-oai-pmh-api-openapi.yml
- filename: uab-search-api-openapi.yml
  format: yaml
  label: Autonomous University of Barcelona Search API
  slug: uab-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uab/openapi/uab-search-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: uab.cat
  spf: true
hosts:
- cert_expires: Feb  6 08:22:40 2027 GMT
  host: www.uab.cat
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  6 08:22:40 2027 GMT
  host: traces.uab.cat
  hsts: false
  https: true
  tls_version: TLSv1.2
- cert_expires: Feb  6 08:22:40 2027 GMT
  host: ifmuc.uab.cat
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Autonomous University of Barcelona Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Autonomous University of Barcelona, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Autonomous University of Barcelona
provider_slug: uab
slug: uab-domain-security
source_filename: uab-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uab.cat\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 08:22:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: traces.uab.cat\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  6 08:22:40 2027 GMT\n  hsts: false\n- host: ifmuc.uab.cat\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  6 08:22:40 2027 GMT\n  hsts: false\ndomains:\n- domain: uab.cat\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uab/security/uab-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Spain
- Catalonia
- Research
- Open Access
- Institutional Repository
- Research Repository
- Research Data
- OAI-PMH
- Identity Federation
- Scholarly Publishing
---
