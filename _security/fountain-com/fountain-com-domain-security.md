---
api_specs:
- filename: fountain-com-applicants-api-openapi.yml
  format: yaml
  label: Fountain Applicants API
  slug: fountain-com-applicants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fountain-com/openapi/fountain-com-applicants-api-openapi.yml
- filename: fountain-com-documents-api-openapi.yml
  format: yaml
  label: Fountain Documents API
  slug: fountain-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fountain-com/openapi/fountain-com-documents-api-openapi.yml
- filename: fountain-com-labels-api-openapi.yml
  format: yaml
  label: Fountain Labels API
  slug: fountain-com-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fountain-com/openapi/fountain-com-labels-api-openapi.yml
- filename: fountain-com-openings-api-openapi.yml
  format: yaml
  label: Fountain Openings API
  slug: fountain-com-openings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fountain-com/openapi/fountain-com-openings-api-openapi.yml
- filename: fountain-com-positions-api-openapi.yml
  format: yaml
  label: Fountain Positions API
  slug: fountain-com-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fountain-com/openapi/fountain-com-positions-api-openapi.yml
- filename: fountain-com-scheduling-api-openapi.yml
  format: yaml
  label: Fountain Scheduling API
  slug: fountain-com-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fountain-com/openapi/fountain-com-scheduling-api-openapi.yml
- filename: fountain-com-stages-api-openapi.yml
  format: yaml
  label: Fountain Stages API
  slug: fountain-com-stages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fountain-com/openapi/fountain-com-stages-api-openapi.yml
- filename: fountain-com-webhooks-api-openapi.yml
  format: yaml
  label: Fountain Webhooks API
  slug: fountain-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fountain-com/openapi/fountain-com-webhooks-api-openapi.yml
- filename: fountain-com-workers-api-openapi.yml
  format: yaml
  label: Fountain Workers API
  slug: fountain-com-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fountain-com/openapi/fountain-com-workers-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: fountain.com
  spf: true
hosts:
- cert_expires: Jan 13 01:41:06 2027 GMT
  host: www.fountain.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 29 01:41:56 2027 GMT
  host: developer.fountain.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 15 01:22:53 2027 GMT
  host: api.fountain.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fountain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fountain, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fountain
provider_slug: fountain-com
slug: fountain-com-domain-security
source_filename: fountain-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fountain.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 01:41:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.fountain.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 01:41:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fountain.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 01:22:53 2027 GMT\n  hsts: null\ndomains:\n- domain: fountain.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fountain-com/security/fountain-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Hiring
- Recruiting
- Applicant Tracking
- Frontline Hiring
- Hourly Workforce
- Human Resources
- Onboarding
---
