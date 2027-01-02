---
api_specs:
- filename: iomete-openapi-generated.yml
  format: yaml
  label: IOMETE API
  slug: iomete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iomete/openapi/_ae-authored/iomete-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: iomete.com
  spf: true
hosts:
- cert_expires: May 10 23:59:59 2027 GMT
  host: www.iomete.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IOMETE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IOMETE, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: IOMETE
provider_slug: iomete
slug: iomete-domain-security
source_filename: iomete-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iomete.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: iomete.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iomete/security/iomete-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Lakehouse
- Sovereign Data
- Artificial Intelligence
- Hybrid Deployment
---
