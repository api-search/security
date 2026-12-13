---
api_specs:
- filename: pilot5-ai-openapi-generated.yml
  format: yaml
  label: Pilot5.ai API
  slug: pilot5-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pilot5-ai/openapi/_ae-authored/pilot5-ai-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pilot5.ai
  spf: true
hosts:
- cert_expires: Jan  5 23:32:42 2027 GMT
  host: pilot5.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pilot5.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pilot5.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pilot5.ai
provider_slug: pilot5-ai
slug: pilot5-ai-domain-security
source_filename: pilot5-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pilot5.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 23:32:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pilot5.ai\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pilot5-ai/security/pilot5-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Decision-Making
- Platform
- Enterprise
- Collaboration
---
