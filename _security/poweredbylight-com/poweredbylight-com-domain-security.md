---
api_specs:
- filename: poweredbylight-com-accounts-api-openapi.yml
  format: yaml
  label: Light Accounts API
  slug: poweredbylight-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poweredbylight-com/openapi/poweredbylight-com-accounts-api-openapi.yml
- filename: poweredbylight-com-contracts-api-openapi.yml
  format: yaml
  label: Light Contracts API
  slug: poweredbylight-com-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poweredbylight-com/openapi/poweredbylight-com-contracts-api-openapi.yml
- filename: poweredbylight-com-details-api-openapi.yml
  format: yaml
  label: Light Details API
  slug: poweredbylight-com-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poweredbylight-com/openapi/poweredbylight-com-details-api-openapi.yml
- filename: poweredbylight-com-devices-api-openapi.yml
  format: yaml
  label: Light Devices API
  slug: poweredbylight-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poweredbylight-com/openapi/poweredbylight-com-devices-api-openapi.yml
- filename: poweredbylight-com-enrollments-api-openapi.yml
  format: yaml
  label: Light Enrollments API
  slug: poweredbylight-com-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poweredbylight-com/openapi/poweredbylight-com-enrollments-api-openapi.yml
- filename: poweredbylight-com-locations-api-openapi.yml
  format: yaml
  label: Light Locations API
  slug: poweredbylight-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poweredbylight-com/openapi/poweredbylight-com-locations-api-openapi.yml
- filename: poweredbylight-com-usage-profiles-api-openapi.yml
  format: yaml
  label: Light Usage Profiles API
  slug: poweredbylight-com-usage-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poweredbylight-com/openapi/poweredbylight-com-usage-profiles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: poweredbylight.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb  1 10:17:40 2027 GMT
  host: www.poweredbylight.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Light Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Light, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Light
provider_slug: poweredbylight-com
slug: poweredbylight-com-domain-security
source_filename: poweredbylight-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.poweredbylight.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 10:17:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: poweredbylight.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/poweredbylight-com/security/poweredbylight-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Energy
- Electricity
- Embedded Finance
- Virtual Power Plants
- Utilities
- White Label
- Clean Energy
---
