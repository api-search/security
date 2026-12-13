---
api_specs:
- filename: planwright-tools-openapi-generated.yml
  format: yaml
  label: PlanWright API
  slug: planwright-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwright-tools/openapi/_ae-authored/planwright-tools-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: planwright.tools
  spf: false
hosts:
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: planwright.tools
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PlanWright Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PlanWright, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: PlanWright
provider_slug: planwright-tools
slug: planwright-tools-domain-security
source_filename: planwright-tools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: planwright.tools\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: planwright.tools\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/planwright-tools/security/planwright-tools-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Artificial Intelligence
- Automation
- Agents
- Software
- Platform
---
