---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: fieldmaterials.com
  spf: true
hosts:
- cert_expires: Jan 28 22:01:15 2027 GMT
  host: www.fieldmaterials.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Field Materials Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Field Materials, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Field Materials
provider_slug: field-materials
slug: field-materials-domain-security
source_filename: field-materials-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fieldmaterials.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:01:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fieldmaterials.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/field-materials/security/field-materials-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Construction Procurement
- Material Management
- AI Agents
- Trade Contractors
- ERP Integration
- Purchase Order Automation
---
