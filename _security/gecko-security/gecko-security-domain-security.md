---
api_specs:
- filename: gecko-security-applications-api-openapi.yml
  format: yaml
  label: Gecko Security Applications API
  slug: gecko-security-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-applications-api-openapi.yml
- filename: gecko-security-integrations-api-openapi.yml
  format: yaml
  label: Gecko Security Integrations API
  slug: gecko-security-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-integrations-api-openapi.yml
- filename: gecko-security-releases-api-openapi.yml
  format: yaml
  label: Gecko Security Releases API
  slug: gecko-security-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-releases-api-openapi.yml
- filename: gecko-security-repositories-api-openapi.yml
  format: yaml
  label: Gecko Security Repositories API
  slug: gecko-security-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-repositories-api-openapi.yml
- filename: gecko-security-scans-api-openapi.yml
  format: yaml
  label: Gecko Security Scans API
  slug: gecko-security-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-scans-api-openapi.yml
- filename: gecko-security-schedules-api-openapi.yml
  format: yaml
  label: Gecko Security Schedules API
  slug: gecko-security-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-schedules-api-openapi.yml
- filename: gecko-security-vulnerabilities-api-openapi.yml
  format: yaml
  label: Gecko Security Vulnerabilities API
  slug: gecko-security-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-vulnerabilities-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: gecko.security
  spf: true
hosts:
- cert_expires: Mar  4 20:58:46 2027 GMT
  host: gecko.security
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gecko Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gecko Security, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gecko Security
provider_slug: gecko-security
slug: gecko-security-domain-security
source_filename: gecko-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gecko.security\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 20:58:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gecko.security\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gecko-security/security/gecko-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Application Security
- Artificial Intelligence
- Code Scanning
- Vulnerability Management
- DevSecOps
- Security
---
