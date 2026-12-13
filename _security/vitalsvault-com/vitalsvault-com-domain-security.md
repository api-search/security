---
api_specs:
- filename: vitalsvault-com-openapi-generated.yml
  format: yaml
  label: Vitals Vault API
  slug: vitalsvault-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitalsvault-com/openapi/_ae-authored/vitalsvault-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: vitalsvault.com
  spf: true
hosts:
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: vitalsvault.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vitals Vault Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vitals Vault, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vitals Vault
provider_slug: vitalsvault-com
slug: vitalsvault-com-domain-security
source_filename: vitalsvault-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vitalsvault.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vitalsvault.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vitalsvault-com/security/vitalsvault-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health
- Lab Testing
- Biomarkers
- Personalized Medicine
- Company
---
