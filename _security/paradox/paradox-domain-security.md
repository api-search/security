---
api_specs:
- filename: paradox-authentication-api-openapi.yml
  format: yaml
  label: Paradox Authentication API
  slug: paradox-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradox/openapi/paradox-authentication-api-openapi.yml
- filename: paradox-candidate-attributes-api-openapi.yml
  format: yaml
  label: Paradox Candidate Attributes API
  slug: paradox-candidate-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradox/openapi/paradox-candidate-attributes-api-openapi.yml
- filename: paradox-candidates-api-openapi.yml
  format: yaml
  label: Paradox Candidates API
  slug: paradox-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradox/openapi/paradox-candidates-api-openapi.yml
- filename: paradox-company-api-openapi.yml
  format: yaml
  label: Paradox Company API
  slug: paradox-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradox/openapi/paradox-company-api-openapi.yml
- filename: paradox-location-areas-api-openapi.yml
  format: yaml
  label: Paradox Location Areas API
  slug: paradox-location-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradox/openapi/paradox-location-areas-api-openapi.yml
- filename: paradox-location-rooms-api-openapi.yml
  format: yaml
  label: Paradox Location Rooms API
  slug: paradox-location-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradox/openapi/paradox-location-rooms-api-openapi.yml
- filename: paradox-locations-api-openapi.yml
  format: yaml
  label: Paradox Locations API
  slug: paradox-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradox/openapi/paradox-locations-api-openapi.yml
- filename: paradox-reporting-api-openapi.yml
  format: yaml
  label: Paradox Reporting API
  slug: paradox-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradox/openapi/paradox-reporting-api-openapi.yml
- filename: paradox-scheduling-api-openapi.yml
  format: yaml
  label: Paradox Scheduling API
  slug: paradox-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradox/openapi/paradox-scheduling-api-openapi.yml
- filename: paradox-user-permissions-api-openapi.yml
  format: yaml
  label: Paradox User Permissions API
  slug: paradox-user-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradox/openapi/paradox-user-permissions-api-openapi.yml
- filename: paradox-users-api-openapi.yml
  format: yaml
  label: Paradox Users API
  slug: paradox-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradox/openapi/paradox-users-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "microsoft.com"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "www.digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: paradox.ai
  spf: true
hosts:
- cert_expires: Feb  9 16:04:11 2027 GMT
  host: www.paradox.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  6 00:15:57 2027 GMT
  host: readme.paradox.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 29 23:59:59 2027 GMT
  host: api.paradox.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Paradox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paradox, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Paradox
provider_slug: paradox
slug: paradox-domain-security
source_filename: paradox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.paradox.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 16:04:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: readme.paradox.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 00:15:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.paradox.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: paradox.ai\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"microsoft.com\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"www.digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paradox/security/paradox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Candidate Screening
- Chatbots
- Conversational AI
- Hiring Automation
- HR Technology
- Interview Scheduling
- Recruiting
- SMS
- Talent Acquisition
---
