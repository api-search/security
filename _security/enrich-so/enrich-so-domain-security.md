---
api_specs:
- filename: enrich-so-email-finder-api-openapi.yml
  format: yaml
  label: Enrich Email Finder API
  slug: enrich-so-email-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-email-finder-api-openapi.yml
- filename: enrich-so-lead-finder-api-openapi.yml
  format: yaml
  label: Enrich Lead Finder API
  slug: enrich-so-lead-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-lead-finder-api-openapi.yml
- filename: enrich-so-phone-finder-api-openapi.yml
  format: yaml
  label: Enrich Phone Finder API
  slug: enrich-so-phone-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-phone-finder-api-openapi.yml
- filename: enrich-so-teams-api-openapi.yml
  format: yaml
  label: Enrich Teams API
  slug: enrich-so-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-teams-api-openapi.yml
- filename: enrich-so-people-search-api-openapi.yml
  format: yaml
  label: Enrich People Search API
  slug: enrich-so-people-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-people-search-api-openapi.yml
- filename: enrich-so-authentication-api-openapi.yml
  format: yaml
  label: Enrich Authentication API
  slug: enrich-so-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-authentication-api-openapi.yml
- filename: enrich-so-company-followers-api-openapi.yml
  format: yaml
  label: Enrich Company Followers API
  slug: enrich-so-company-followers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-company-followers-api-openapi.yml
- filename: enrich-so-company-followers-count-estimation-api-openapi.yml
  format: yaml
  label: Enrich Company Followers/Count Estimation API
  slug: enrich-so-company-followers-count-estimation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-company-followers-count-estimation-api-openapi.yml
- filename: enrich-so-email-validation-api-openapi.yml
  format: yaml
  label: Enrich Email Validation API
  slug: enrich-so-email-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-email-validation-api-openapi.yml
- filename: enrich-so-enrich-api-openapi.yml
  format: yaml
  label: Enrich API
  slug: enrich-so-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-enrich-api-openapi.yml
- filename: enrich-so-ip-to-company-api-openapi.yml
  format: yaml
  label: Enrich IP to Company API
  slug: enrich-so-ip-to-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-ip-to-company-api-openapi.yml
- filename: enrich-so-reverse-email-lookup-api-openapi.yml
  format: yaml
  label: Enrich Reverse Email Lookup API
  slug: enrich-so-reverse-email-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-reverse-email-lookup-api-openapi.yml
- filename: enrich-so-wallets-api-openapi.yml
  format: yaml
  label: Enrich Wallets API
  slug: enrich-so-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-wallets-api-openapi.yml
- filename: enrich-so-account-api-openapi.yml
  format: yaml
  label: Enrich Account API
  slug: enrich-so-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-account-api-openapi.yml
- filename: enrich-so-company-intelligence-api-openapi.yml
  format: yaml
  label: Enrich Company Intelligence API
  slug: enrich-so-company-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-company-intelligence-api-openapi.yml
- filename: enrich-so-email-verification-api-openapi.yml
  format: yaml
  label: Enrich Email Verification API
  slug: enrich-so-email-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-email-verification-api-openapi.yml
- filename: enrich-so-person-enrichment-api-openapi.yml
  format: yaml
  label: Enrich Person Enrichment API
  slug: enrich-so-person-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-person-enrichment-api-openapi.yml
- filename: enrich-so-webhooks-api-openapi.yml
  format: yaml
  label: Enrich Webhooks API
  slug: enrich-so-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enrich-so/openapi/enrich-so-webhooks-api-openapi.yml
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
  domain: enrich.so
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 12:38:32 2027 GMT
  host: www.enrich.so
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 00:07:43 2027 GMT
  host: doc.enrich.so
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 00:29:46 2027 GMT
  host: dev.enrich.so
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Enrich Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Enrich, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Enrich
provider_slug: enrich-so
slug: enrich-so-domain-security
source_filename: enrich-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.enrich.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:38:32 2027 GMT\n  hsts: null\n- host: doc.enrich.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 00:07:43 2027 GMT\n  hsts: false\n- host: dev.enrich.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 00:29:46 2027 GMT\n  hsts: null\ndomains:\n- domain: enrich.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/enrich-so/security/enrich-so-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Data Enrichment
- Contact Discovery
- Web Intelligence
- B2B Data
- Lead Enrichment
- Email Finder
- Email Verification
- Phone Numbers
- People Search
- IP Intelligence
- LinkedIn
- Reference Data
- MCP
---
