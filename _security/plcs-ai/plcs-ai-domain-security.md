---
api_specs:
- filename: plcs-ai-openapi-generated.yml
  format: yaml
  label: PLCs.ai API
  slug: plcs-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plcs-ai/openapi/_ae-authored/plcs-ai-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "globalsign.com"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: true
  domain: plcs.ai
  spf: true
hosts:
- cert_expires: Jan 14 09:17:52 2027 GMT
  host: plcs.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PLCs.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PLCs.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: PLCs.ai
provider_slug: plcs-ai
slug: plcs-ai-domain-security
source_filename: plcs-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plcs.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 09:17:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: plcs.ai\n  dnssec: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plcs-ai/security/plcs-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Industrial Automation
- PLC
- Documentation
- Troubleshooting
---
