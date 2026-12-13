---
api_specs:
- filename: thefomite-com-census-api-openapi.yml
  format: yaml
  label: The Fomite Census API
  slug: thefomite-com-census-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefomite-com/openapi/thefomite-com-census-api-openapi.yml
- filename: thefomite-com-vault-api-openapi.yml
  format: yaml
  label: The Fomite Vault API
  slug: thefomite-com-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefomite-com/openapi/thefomite-com-vault-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: thefomite.com
  spf: true
hosts:
- cert_expires: Jan 15 23:13:41 2027 GMT
  host: thefomite.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Fomite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Fomite, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: The Fomite
provider_slug: thefomite-com
slug: thefomite-com-domain-security
source_filename: thefomite-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thefomite.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 23:13:41 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: thefomite.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thefomite-com/security/thefomite-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AI Agents
- Data
- OpenAPI
- Tools
- Monitoring
---
