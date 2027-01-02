---
api_specs:
- filename: walleot-com-openapi-generated.yml
  format: yaml
  label: Walleot API
  slug: walleot-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walleot-com/openapi/_ae-authored/walleot-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: walleot.com
  spf: true
hosts:
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: walleot.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Walleot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Walleot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Walleot
provider_slug: walleot-com
slug: walleot-com-domain-security
source_filename: walleot-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: walleot.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: walleot.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/walleot-com/security/walleot-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Payments
- AI Agents
- MCP
- Agentic Commerce
- Micropayments
---
