---
api_specs:
- filename: sectora-io-sca-api-openapi.yml
  format: yaml
  label: Sectora SCA API
  slug: sectora-io-sca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-sca-api-openapi.yml
- filename: sectora-io-scans-api-openapi.yml
  format: yaml
  label: Sectora Scans API
  slug: sectora-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-scans-api-openapi.yml
- filename: sectora-io-secrets-api-openapi.yml
  format: yaml
  label: Sectora Secrets API
  slug: sectora-io-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-secrets-api-openapi.yml
- filename: sectora-io-vulnerabilities-api-openapi.yml
  format: yaml
  label: Sectora Vulnerabilities API
  slug: sectora-io-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-vulnerabilities-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: sectora.io
  spf: true
hosts:
- cert_expires: Dec 30 19:15:48 2026 GMT
  host: sectora.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sectora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sectora, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sectora
provider_slug: sectora-io
slug: sectora-io-domain-security
source_filename: sectora-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sectora.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 19:15:48 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sectora.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sectora-io/security/sectora-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Application Security
- SAST
- DAST
- WAF
- Browser Shield
- Supply Chain Security
- API Security
- Threat Intelligence
---
