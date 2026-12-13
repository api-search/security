---
api_specs:
- filename: personio-absence-periods-api-openapi.yml
  format: yaml
  label: Personio Absence Periods API
  slug: personio-absence-periods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-absence-periods-api-openapi.yml
- filename: personio-auth-api-openapi.yml
  format: yaml
  label: Personio Auth API
  slug: personio-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-auth-api-openapi.yml
- filename: personio-persons-api-openapi.yml
  format: yaml
  label: Personio Persons API
  slug: personio-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-persons-api-openapi.yml
- filename: personio-projects-api-openapi.yml
  format: yaml
  label: Personio Projects API
  slug: personio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-projects-api-openapi.yml
- filename: personio-webhooks-api-openapi.yml
  format: yaml
  label: Personio Webhooks API
  slug: personio-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: personio.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: personio.de
  spf: true
hosts:
- cert_expires: Mar  2 15:44:23 2027 GMT
  host: www.personio.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 16 23:18:15 2027 GMT
  host: developer.personio.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun  2 15:26:42 2027 GMT
  host: api.personio.de
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Personio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Personio, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Personio
provider_slug: personio
slug: personio-domain-security
source_filename: personio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.personio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 15:44:23 2027 GMT\n  hsts: null\n- host: developer.personio.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 23:18:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.personio.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 15:26:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: personio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: personio.de\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/personio/security/personio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- HRIS
- Recruiting
- Applicant Tracking
- Absence Management
- Time Tracking
- Europe HR
---
