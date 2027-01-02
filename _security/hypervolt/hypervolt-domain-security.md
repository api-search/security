---
api_specs:
- filename: hypervolt-account-api-openapi.yml
  format: yaml
  label: Hypervolt Account API
  slug: hypervolt-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-account-api-openapi.yml
- filename: hypervolt-address-api-openapi.yml
  format: yaml
  label: Hypervolt Address API
  slug: hypervolt-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-address-api-openapi.yml
- filename: hypervolt-adoption-api-openapi.yml
  format: yaml
  label: Hypervolt Adoption API
  slug: hypervolt-adoption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-adoption-api-openapi.yml
- filename: hypervolt-adoption-codes-api-openapi.yml
  format: yaml
  label: Hypervolt Adoption Codes API
  slug: hypervolt-adoption-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-adoption-codes-api-openapi.yml
- filename: hypervolt-analytics-api-openapi.yml
  format: yaml
  label: Hypervolt Analytics API
  slug: hypervolt-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-analytics-api-openapi.yml
- filename: hypervolt-charger-api-openapi.yml
  format: yaml
  label: Hypervolt Charger API
  slug: hypervolt-charger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-charger-api-openapi.yml
- filename: hypervolt-flex-registration-activity-summary-api-openapi.yml
  format: yaml
  label: Hypervolt Flex Registration Activity Summary API
  slug: hypervolt-flex-registration-activity-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-flex-registration-activity-summary-api-openapi.yml
- filename: hypervolt-jwt-refresh-api-openapi.yml
  format: yaml
  label: Hypervolt JWT Refresh API
  slug: hypervolt-jwt-refresh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-jwt-refresh-api-openapi.yml
- filename: hypervolt-metrics-api-openapi.yml
  format: yaml
  label: Hypervolt Metrics API
  slug: hypervolt-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-metrics-api-openapi.yml
- filename: hypervolt-ota-api-openapi.yml
  format: yaml
  label: Hypervolt Ota API
  slug: hypervolt-ota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-ota-api-openapi.yml
- filename: hypervolt-other-api-openapi.yml
  format: yaml
  label: Hypervolt Other API
  slug: hypervolt-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-other-api-openapi.yml
- filename: hypervolt-placement-api-openapi.yml
  format: yaml
  label: Hypervolt Placement API
  slug: hypervolt-placement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-placement-api-openapi.yml
- filename: hypervolt-profile-api-openapi.yml
  format: yaml
  label: Hypervolt Profile API
  slug: hypervolt-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-profile-api-openapi.yml
- filename: hypervolt-reporting-api-openapi.yml
  format: yaml
  label: Hypervolt Reporting API
  slug: hypervolt-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-reporting-api-openapi.yml
- filename: hypervolt-timeline-api-openapi.yml
  format: yaml
  label: Hypervolt Timeline API
  slug: hypervolt-timeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-timeline-api-openapi.yml
- filename: hypervolt-user-api-openapi.yml
  format: yaml
  label: Hypervolt User API
  slug: hypervolt-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypervolt/openapi/hypervolt-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hypervolt.co.uk
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 23:59:59 2027 GMT
  host: hypervolt.co.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 23:59:59 2027 GMT
  host: api.hypervolt.co.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hypervolt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hypervolt, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hypervolt
provider_slug: hypervolt
slug: hypervolt-domain-security
source_filename: hypervolt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hypervolt.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.hypervolt.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hypervolt.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hypervolt/security/hypervolt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Electric Vehicles
- Chargers
- United Kingdom
- Sustainability
---
