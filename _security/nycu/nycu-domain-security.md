---
api_specs:
- filename: nycu-profile-api-openapi.yml
  format: yaml
  label: National Yang Ming Chiao Tung University Profile API
  slug: nycu-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nycu/openapi/nycu-profile-api-openapi.yml
- filename: nycu-oauth-api-openapi.yml
  format: yaml
  label: National Yang Ming Chiao Tung University O Auth API
  slug: nycu-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nycu/openapi/nycu-oauth-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: nycu.edu.tw
  spf: true
hosts:
- cert_expires: Feb 22 05:03:38 2027 GMT
  host: www.nycu.edu.tw
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 27 15:59:59 2027 GMT
  host: dataverse.lib.nycu.edu.tw
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 27 15:59:59 2027 GMT
  host: ir.lib.nycu.edu.tw
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: National Yang Ming Chiao Tung University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Yang Ming Chiao Tung University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: National Yang Ming Chiao Tung University
provider_slug: nycu
slug: nycu-domain-security
source_filename: nycu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nycu.edu.tw\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 05:03:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dataverse.lib.nycu.edu.tw\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: ir.lib.nycu.edu.tw\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nycu.edu.tw\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nycu/security/nycu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Taiwan
- Identity
- OAuth
- Authentication
- SSO
- Research Data
- Institutional Repository
- Library
- Metadata
- OAI-PMH
- Identity Federation
---
