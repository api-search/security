---
api_specs:
- filename: jebbit-auth-api-openapi.yml
  format: yaml
  label: Jebbit Auth API
  slug: jebbit-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jebbit/openapi/jebbit-auth-api-openapi.yml
- filename: jebbit-businesses-api-openapi.yml
  format: yaml
  label: Jebbit Businesses API
  slug: jebbit-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jebbit/openapi/jebbit-businesses-api-openapi.yml
- filename: jebbit-campaigns-api-openapi.yml
  format: yaml
  label: Jebbit Campaigns API
  slug: jebbit-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jebbit/openapi/jebbit-campaigns-api-openapi.yml
- filename: jebbit-feed-columns-api-openapi.yml
  format: yaml
  label: Jebbit Feed Columns API
  slug: jebbit-feed-columns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jebbit/openapi/jebbit-feed-columns-api-openapi.yml
- filename: jebbit-feed-rows-api-openapi.yml
  format: yaml
  label: Jebbit Feed Rows API
  slug: jebbit-feed-rows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jebbit/openapi/jebbit-feed-rows-api-openapi.yml
- filename: jebbit-feeds-api-openapi.yml
  format: yaml
  label: Jebbit Feeds API
  slug: jebbit-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jebbit/openapi/jebbit-feeds-api-openapi.yml
- filename: jebbit-integration-historic-backfills-api-openapi.yml
  format: yaml
  label: Jebbit Integration Historic Backfills API
  slug: jebbit-integration-historic-backfills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jebbit/openapi/jebbit-integration-historic-backfills-api-openapi.yml
- filename: jebbit-integration-mappings-api-openapi.yml
  format: yaml
  label: Jebbit Integration Mappings API
  slug: jebbit-integration-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jebbit/openapi/jebbit-integration-mappings-api-openapi.yml
- filename: jebbit-integrations-api-openapi.yml
  format: yaml
  label: Jebbit Integrations API
  slug: jebbit-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jebbit/openapi/jebbit-integrations-api-openapi.yml
- filename: jebbit-launch-links-api-openapi.yml
  format: yaml
  label: Jebbit Launch Links API
  slug: jebbit-launch-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jebbit/openapi/jebbit-launch-links-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jebbit.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 17 22:13:46 2027 GMT
  host: jebbit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 25 10:42:22 2027 GMT
  host: developers.jebbit.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 25 10:42:22 2027 GMT
  host: api2.jebbit.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Jebbit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jebbit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Jebbit
provider_slug: jebbit
slug: jebbit-domain-security
source_filename: jebbit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jebbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 22:13:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.jebbit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 10:42:22 2027 GMT\n  hsts: false\n- host: api2.jebbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 10:42:22 2027 GMT\n  hsts: null\ndomains:\n- domain: jebbit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jebbit/security/jebbit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Interactive Experiences
- Zero-Party Data
- First-Party Data
- Marketing
- Quizzes
- Product Feeds
- Webhook
- Customer Data
- JSON:API
---
