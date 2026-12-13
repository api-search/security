---
api_specs:
- filename: gomboc-ai-core-openapi-generated.yml
  format: yaml
  label: Gomboc AI core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gomboc-ai/openapi/_ae-authored/gomboc-ai-core-openapi-generated.yml
- filename: gomboc-ai-orl-openapi-generated.yml
  format: yaml
  label: Gomboc AI orl API
  slug: orl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gomboc-ai/openapi/_ae-authored/gomboc-ai-orl-openapi-generated.yml
- filename: gomboc-ai-policy-management-openapi-generated.yml
  format: yaml
  label: Gomboc AI policy management API
  slug: policy-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gomboc-ai/openapi/_ae-authored/gomboc-ai-policy-management-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: gomboc.ai
  spf: true
hosts:
- cert_expires: Jan 13 23:22:53 2027 GMT
  host: www.gomboc.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gomboc AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gomboc AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gomboc AI
provider_slug: gomboc-ai
slug: gomboc-ai-domain-security
source_filename: gomboc-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gomboc.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 23:22:53 2027 GMT\n  hsts: false\ndomains:\n- domain: gomboc.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gomboc-ai/security/gomboc-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Code Security
- IaC Remediation
- Platform Engineering
- Security Teams
- DevOps
- Cloud Security
---
