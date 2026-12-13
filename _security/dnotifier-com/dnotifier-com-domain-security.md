---
api_specs:
- filename: dnotifier-com-openapi-generated.yml
  format: yaml
  label: DNotifier API
  slug: dnotifier-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnotifier-com/openapi/_ae-authored/dnotifier-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: dnotifier.com
  spf: true
hosts:
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: www.dnotifier.com
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DNotifier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DNotifier, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DNotifier
provider_slug: dnotifier-com
slug: dnotifier-com-domain-security
source_filename: dnotifier-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dnotifier.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: dnotifier.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dnotifier-com/security/dnotifier-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agent Platform
- Multi-Agent Orchestration
- SDK
- SaaS Integration
- Semantic Search
- Workflow Automation
---
