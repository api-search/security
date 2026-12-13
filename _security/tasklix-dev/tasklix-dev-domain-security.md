---
api_specs:
- filename: tasklix-dev-auth-api-openapi.yml
  format: yaml
  label: Tasklix Auth API
  slug: tasklix-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tasklix-dev/openapi/tasklix-dev-auth-api-openapi.yml
- filename: tasklix-dev-fleet-api-openapi.yml
  format: yaml
  label: Tasklix Fleet API
  slug: tasklix-dev-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tasklix-dev/openapi/tasklix-dev-fleet-api-openapi.yml
- filename: tasklix-dev-well-known-api-openapi.yml
  format: yaml
  label: Tasklix .well Known API
  slug: tasklix-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tasklix-dev/openapi/tasklix-dev-well-known-api-openapi.yml
- filename: tasklix-dev-workspaces-api-openapi.yml
  format: yaml
  label: Tasklix Workspaces API
  slug: tasklix-dev-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tasklix-dev/openapi/tasklix-dev-workspaces-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: tasklix.dev
  spf: true
hosts:
- cert_expires: Jan 30 16:48:19 2027 GMT
  host: tasklix.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tasklix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tasklix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Tasklix
provider_slug: tasklix-dev
slug: tasklix-dev-domain-security
source_filename: tasklix-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tasklix.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:48:19 2027 GMT\n  hsts: false\ndomains:\n- domain: tasklix.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tasklix-dev/security/tasklix-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- Automation
- Fleet Management
- Coordination
---
