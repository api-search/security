---
api_specs:
- filename: dimensionalos-activate-api-openapi.yml
  format: yaml
  label: Dimensional Activate API
  slug: dimensionalos-activate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-activate-api-openapi.yml
- filename: dimensionalos-auth-api-openapi.yml
  format: yaml
  label: Dimensional Auth API
  slug: dimensionalos-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-auth-api-openapi.yml
- filename: dimensionalos-compute-api-openapi.yml
  format: yaml
  label: Dimensional Compute API
  slug: dimensionalos-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-compute-api-openapi.yml
- filename: dimensionalos-console-api-openapi.yml
  format: yaml
  label: Dimensional Console API
  slug: dimensionalos-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-console-api-openapi.yml
- filename: dimensionalos-data-api-openapi.yml
  format: yaml
  label: Dimensional Data API
  slug: dimensionalos-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-data-api-openapi.yml
- filename: dimensionalos-dimos-cloud-api-openapi.yml
  format: yaml
  label: Dimensional Dimos Cloud API
  slug: dimensionalos-dimos-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-dimos-cloud-api-openapi.yml
- filename: dimensionalos-health-api-openapi.yml
  format: yaml
  label: Dimensional Health API
  slug: dimensionalos-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-health-api-openapi.yml
- filename: dimensionalos-keys-api-openapi.yml
  format: yaml
  label: Dimensional Keys API
  slug: dimensionalos-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-keys-api-openapi.yml
- filename: dimensionalos-portal-api-openapi.yml
  format: yaml
  label: Dimensional Portal API
  slug: dimensionalos-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-portal-api-openapi.yml
- filename: dimensionalos-session-api-openapi.yml
  format: yaml
  label: Dimensional Session API
  slug: dimensionalos-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-session-api-openapi.yml
- filename: dimensionalos-sessions-api-openapi.yml
  format: yaml
  label: Dimensional Sessions API
  slug: dimensionalos-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dimensionalos/openapi/dimensionalos-sessions-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: dimensional.org
  spf: true
hosts:
- cert_expires: May 11 03:57:39 2027 GMT
  host: dimensional.org
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dimensional Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dimensional, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Dimensional
provider_slug: dimensionalos
slug: dimensionalos-domain-security
source_filename: dimensionalos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dimensional.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 03:57:39 2027 GMT\n  hsts: false\ndomains:\n- domain: dimensional.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dimensionalos/security/dimensionalos-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Robotics
- Open Source
- Operating Systems
- Artificial Intelligence
- Agents
- Python
---
