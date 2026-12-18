---
api_specs:
- filename: drymerge-agent-api-openapi.yml
  format: yaml
  label: DryMerge Agent API
  slug: drymerge-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drymerge/openapi/drymerge-agent-api-openapi.yml
- filename: drymerge-generate-api-openapi.yml
  format: yaml
  label: DryMerge Generate API
  slug: drymerge-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drymerge/openapi/drymerge-generate-api-openapi.yml
- filename: drymerge-tenant-api-openapi.yml
  format: yaml
  label: DryMerge Tenant API
  slug: drymerge-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drymerge/openapi/drymerge-tenant-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: drymerge.com
  spf: true
hosts:
- cert_expires: Feb 15 21:28:52 2027 GMT
  host: www.drymerge.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DryMerge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DryMerge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DryMerge
provider_slug: drymerge
slug: drymerge-domain-security
source_filename: drymerge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.drymerge.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 21:28:52 2027 GMT\n  hsts: false\ndomains:\n- domain: drymerge.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/drymerge/security/drymerge-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- CRM
- Sales Automation
- Data Entry Automation
- Integrations
---
