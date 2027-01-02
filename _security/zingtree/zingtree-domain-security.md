---
api_specs:
- filename: zingtree-openapi-generated.yml
  format: yaml
  label: Zingtree REST API
  slug: zingtree-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zingtree/openapi/_ae-authored/zingtree-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: zingtree.com
  spf: true
hosts:
- cert_expires: Feb  7 05:37:05 2027 GMT
  host: zingtree.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Dec 31 23:41:42 2026 GMT
  host: help.zingtree.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zingtree Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zingtree, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zingtree
provider_slug: zingtree
slug: zingtree-domain-security
source_filename: zingtree-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zingtree.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:37:05 2027 GMT\n  hsts: null\n- host: help.zingtree.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 23:41:42 2026 GMT\n  hsts: null\ndomains:\n- domain: zingtree.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zingtree/security/zingtree-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Decision Trees
- Workflow Automation
- Contact Center
- Customer Service
- Agent Guidance
- No-Code
---
