---
api_specs:
- filename: shelpful-accounts-api-openapi.yml
  format: yaml
  label: Shelpful Accounts API
  slug: shelpful-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-accounts-api-openapi.yml
- filename: shelpful-buckets-api-openapi.yml
  format: yaml
  label: Shelpful Buckets API
  slug: shelpful-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-buckets-api-openapi.yml
- filename: shelpful-completions-api-openapi.yml
  format: yaml
  label: Shelpful Completions API
  slug: shelpful-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-completions-api-openapi.yml
- filename: shelpful-funnel-event-api-openapi.yml
  format: yaml
  label: Shelpful Funnel Event API
  slug: shelpful-funnel-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-funnel-event-api-openapi.yml
- filename: shelpful-health-api-openapi.yml
  format: yaml
  label: Shelpful Health API
  slug: shelpful-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-health-api-openapi.yml
- filename: shelpful-location-triggers-api-openapi.yml
  format: yaml
  label: Shelpful Location Triggers API
  slug: shelpful-location-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-location-triggers-api-openapi.yml
- filename: shelpful-messages-api-openapi.yml
  format: yaml
  label: Shelpful Messages API
  slug: shelpful-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-messages-api-openapi.yml
- filename: shelpful-notifications-api-openapi.yml
  format: yaml
  label: Shelpful Notifications API
  slug: shelpful-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-notifications-api-openapi.yml
- filename: shelpful-onboarding-api-openapi.yml
  format: yaml
  label: Shelpful Onboarding API
  slug: shelpful-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-onboarding-api-openapi.yml
- filename: shelpful-organization-api-openapi.yml
  format: yaml
  label: Shelpful Organization API
  slug: shelpful-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-organization-api-openapi.yml
- filename: shelpful-revenuecat-api-openapi.yml
  format: yaml
  label: Shelpful Revenue Cat API
  slug: shelpful-revenuecat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-revenuecat-api-openapi.yml
- filename: shelpful-shortcuts-api-openapi.yml
  format: yaml
  label: Shelpful Shortcuts API
  slug: shelpful-shortcuts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-shortcuts-api-openapi.yml
- filename: shelpful-smart-tag-triggers-api-openapi.yml
  format: yaml
  label: Shelpful Smart Tag Triggers API
  slug: shelpful-smart-tag-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-smart-tag-triggers-api-openapi.yml
- filename: shelpful-user-profile-api-openapi.yml
  format: yaml
  label: Shelpful User Profile API
  slug: shelpful-user-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-user-profile-api-openapi.yml
- filename: shelpful-user-settings-api-openapi.yml
  format: yaml
  label: Shelpful User Settings API
  slug: shelpful-user-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-user-settings-api-openapi.yml
- filename: shelpful-well-known-api-openapi.yml
  format: yaml
  label: Shelpful .well Known API
  slug: shelpful-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-well-known-api-openapi.yml
- filename: shelpful-to-dos-api-openapi.yml
  format: yaml
  label: Shelpful To Dos API
  slug: shelpful-to-dos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-to-dos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shelpful.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 10 18:08:46 2027 GMT
  host: shelpful.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shelpful Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shelpful, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Shelpful
provider_slug: shelpful
slug: shelpful-domain-security
source_filename: shelpful-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shelpful.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 18:08:46 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: shelpful.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shelpful/security/shelpful-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Task Manager
- NFC Stickers
- Automation
- ADHD Support
---
