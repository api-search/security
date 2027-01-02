---
api_specs:
- filename: upwork-authentication-api-openapi.yml
  format: yaml
  label: Upwork Authentication API
  slug: upwork-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwork/openapi/upwork-authentication-api-openapi.yml
- filename: upwork-contracts-api-openapi.yml
  format: yaml
  label: Upwork Contracts API
  slug: upwork-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwork/openapi/upwork-contracts-api-openapi.yml
- filename: upwork-jobs-api-openapi.yml
  format: yaml
  label: Upwork Jobs API
  slug: upwork-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwork/openapi/upwork-jobs-api-openapi.yml
- filename: upwork-messages-api-openapi.yml
  format: yaml
  label: Upwork Messages API
  slug: upwork-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwork/openapi/upwork-messages-api-openapi.yml
- filename: upwork-organizations-api-openapi.yml
  format: yaml
  label: Upwork Organizations API
  slug: upwork-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwork/openapi/upwork-organizations-api-openapi.yml
- filename: upwork-profiles-api-openapi.yml
  format: yaml
  label: Upwork Profiles API
  slug: upwork-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwork/openapi/upwork-profiles-api-openapi.yml
- filename: upwork-reports-api-openapi.yml
  format: yaml
  label: Upwork Reports API
  slug: upwork-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upwork/openapi/upwork-reports-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: upwork.com
  spf: true
hosts:
- cert_expires: Feb  4 06:37:56 2027 GMT
  host: www.upwork.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  4 06:37:56 2027 GMT
  host: api.upwork.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Upwork Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Upwork, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Upwork
provider_slug: upwork
slug: upwork-domain-security
source_filename: upwork-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.upwork.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 06:37:56 2027 GMT\n  hsts: null\n- host: api.upwork.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 06:37:56 2027 GMT\n  hsts: null\ndomains:\n- domain: upwork.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upwork/security/upwork-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Freelancing
- Job
- Talent
- Marketplace
- Contracts
- Hiring
---
