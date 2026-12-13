---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: companyregistryapi.com
  spf: true
hosts:
- cert_expires: Jan  4 23:14:44 2027 GMT
  host: companyregistryapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CompanyRegistryAPI.com (Coragrid) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CompanyRegistryAPI.com (Coragrid), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CompanyRegistryAPI.com (Coragrid)
provider_slug: companyregistryapi-com
slug: companyregistryapi-com-domain-security
source_filename: companyregistryapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: companyregistryapi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 23:14:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: companyregistryapi.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/companyregistryapi-com/security/companyregistryapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company Data
- Search
- Registry
- Free Tier
- International
- JSON
- Coragrid
---
