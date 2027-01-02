---
api_specs:
- filename: station-a-account-api-openapi.yml
  format: yaml
  label: Station A Account API
  slug: station-a-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/station-a/openapi/station-a-account-api-openapi.yml
- filename: station-a-admin-api-openapi.yml
  format: yaml
  label: Station A Admin API
  slug: station-a-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/station-a/openapi/station-a-admin-api-openapi.yml
- filename: station-a-auth-api-openapi.yml
  format: yaml
  label: Station A Auth API
  slug: station-a-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/station-a/openapi/station-a-auth-api-openapi.yml
- filename: station-a-content-api-openapi.yml
  format: yaml
  label: Station A Content API
  slug: station-a-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/station-a/openapi/station-a-content-api-openapi.yml
- filename: station-a-export-api-openapi.yml
  format: yaml
  label: Station A Export API
  slug: station-a-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/station-a/openapi/station-a-export-api-openapi.yml
- filename: station-a-link-api-openapi.yml
  format: yaml
  label: Station A Link API
  slug: station-a-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/station-a/openapi/station-a-link-api-openapi.yml
- filename: station-a-maps-api-openapi.yml
  format: yaml
  label: Station A Maps API
  slug: station-a-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/station-a/openapi/station-a-maps-api-openapi.yml
- filename: station-a-marketplace-api-openapi.yml
  format: yaml
  label: Station A Marketplace API
  slug: station-a-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/station-a/openapi/station-a-marketplace-api-openapi.yml
- filename: station-a-meta-api-openapi.yml
  format: yaml
  label: Station A Meta API
  slug: station-a-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/station-a/openapi/station-a-meta-api-openapi.yml
- filename: station-a-organization-api-openapi.yml
  format: yaml
  label: Station A Organization API
  slug: station-a-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/station-a/openapi/station-a-organization-api-openapi.yml
- filename: station-a-portfolio-api-openapi.yml
  format: yaml
  label: Station A Portfolio API
  slug: station-a-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/station-a/openapi/station-a-portfolio-api-openapi.yml
- filename: station-a-portfolio-review-api-openapi.yml
  format: yaml
  label: Station A portfolio review API
  slug: station-a-portfolio-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/station-a/openapi/station-a-portfolio-review-api-openapi.yml
- filename: station-a-projects-api-openapi.yml
  format: yaml
  label: Station A Projects API
  slug: station-a-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/station-a/openapi/station-a-projects-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stationa.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - miro
  - notion
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb 12 18:21:15 2027 GMT
  host: stationa.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Station A Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Station A, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Station A
provider_slug: station-a
slug: station-a-domain-security
source_filename: station-a-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stationa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 18:21:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stationa.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/station-a/security/station-a-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Real Estate
- Battery Storage
- Clean Power
- Platform
- Company
---
