---
api_specs:
- filename: decisionterrain-openapi-generated.yml
  format: yaml
  label: Decision Terrain API
  slug: decisionterrain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionterrain/openapi/_ae-authored/decisionterrain-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: decisionterrain.com
  spf: true
hosts:
- cert_expires: Dec 31 19:56:42 2026 GMT
  host: decisionterrain.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Decision Terrain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Decision Terrain, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Decision Terrain
provider_slug: decisionterrain
slug: decisionterrain-domain-security
source_filename: decisionterrain-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: decisionterrain.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 19:56:42 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: decisionterrain.com\n  dnssec: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/decisionterrain/security/decisionterrain-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Enterprise
- Government
- Auditable
- Integration
---
