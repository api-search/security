---
api_specs:
- filename: zihin-ai-openapi-generated.yml
  format: yaml
  label: Zihin.ai API
  slug: zihin-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zihin-ai/openapi/_ae-authored/zihin-ai-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 iodef "mailto:contact@zihin.ai"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zihin.ai
  spf: true
hosts:
- cert_expires: Feb  5 23:48:47 2027 GMT
  host: zihin.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zihin.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zihin.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zihin.ai
provider_slug: zihin-ai
slug: zihin-ai-domain-security
source_filename: zihin-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zihin.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:48:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zihin.ai\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:contact@zihin.ai\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zihin-ai/security/zihin-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Automation
- Enterprise
- Platform
---
