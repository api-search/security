---
api_specs:
- filename: pirsch-access-links-api-openapi.yml
  format: yaml
  label: Pirsch Access Links API
  slug: pirsch-access-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirsch/openapi/pirsch-access-links-api-openapi.yml
- filename: pirsch-authentication-api-openapi.yml
  format: yaml
  label: Pirsch Authentication API
  slug: pirsch-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirsch/openapi/pirsch-authentication-api-openapi.yml
- filename: pirsch-clients-api-openapi.yml
  format: yaml
  label: Pirsch Clients API
  slug: pirsch-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirsch/openapi/pirsch-clients-api-openapi.yml
- filename: pirsch-conversion-goals-api-openapi.yml
  format: yaml
  label: Pirsch Conversion Goals API
  slug: pirsch-conversion-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirsch/openapi/pirsch-conversion-goals-api-openapi.yml
- filename: pirsch-domains-api-openapi.yml
  format: yaml
  label: Pirsch Domains API
  slug: pirsch-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirsch/openapi/pirsch-domains-api-openapi.yml
- filename: pirsch-email-reports-api-openapi.yml
  format: yaml
  label: Pirsch Email Reports API
  slug: pirsch-email-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirsch/openapi/pirsch-email-reports-api-openapi.yml
- filename: pirsch-funnels-api-openapi.yml
  format: yaml
  label: Pirsch Funnels API
  slug: pirsch-funnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirsch/openapi/pirsch-funnels-api-openapi.yml
- filename: pirsch-members-api-openapi.yml
  format: yaml
  label: Pirsch Members API
  slug: pirsch-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirsch/openapi/pirsch-members-api-openapi.yml
- filename: pirsch-short-links-api-openapi.yml
  format: yaml
  label: Pirsch Short Links API
  slug: pirsch-short-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirsch/openapi/pirsch-short-links-api-openapi.yml
- filename: pirsch-statistics-api-openapi.yml
  format: yaml
  label: Pirsch Statistics API
  slug: pirsch-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirsch/openapi/pirsch-statistics-api-openapi.yml
- filename: pirsch-tracking-api-openapi.yml
  format: yaml
  label: Pirsch Tracking API
  slug: pirsch-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirsch/openapi/pirsch-tracking-api-openapi.yml
- filename: pirsch-traffic-management-api-openapi.yml
  format: yaml
  label: Pirsch Traffic Management API
  slug: pirsch-traffic-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirsch/openapi/pirsch-traffic-management-api-openapi.yml
- filename: pirsch-user-api-openapi.yml
  format: yaml
  label: Pirsch User API
  slug: pirsch-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirsch/openapi/pirsch-user-api-openapi.yml
- filename: pirsch-views-api-openapi.yml
  format: yaml
  label: Pirsch Views API
  slug: pirsch-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirsch/openapi/pirsch-views-api-openapi.yml
- filename: pirsch-webhooks-api-openapi.yml
  format: yaml
  label: Pirsch Webhooks API
  slug: pirsch-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirsch/openapi/pirsch-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pirsch.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 11:25:58 2027 GMT
  host: pirsch.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 13:16:57 2027 GMT
  host: docs.pirsch.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 02:06:00 2027 GMT
  host: api.pirsch.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pirsch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pirsch, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pirsch
provider_slug: pirsch
slug: pirsch-domain-security
source_filename: pirsch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pirsch.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 11:25:58 2027 GMT\n  hsts: false\n- host: docs.pirsch.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 13:16:57 2027 GMT\n  hsts: false\n- host: api.pirsch.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 02:06:00 2027 GMT\n  hsts: null\ndomains:\n- domain: pirsch.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pirsch/security/pirsch-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Analytics
- Web Analytics
- Privacy
- GDPR
- Cookie-Free
- Page Views
- Sessions
- Event
- Conversion Goals
- Funnels
- Traffic Sources
---
