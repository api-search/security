---
api_specs:
- filename: rosterfy-account-module-api-openapi.yml
  format: yaml
  label: Rosterfy Account Module API
  slug: rosterfy-account-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-account-module-api-openapi.yml
- filename: rosterfy-authentication-api-openapi.yml
  format: yaml
  label: Rosterfy Authentication API
  slug: rosterfy-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-authentication-api-openapi.yml
- filename: rosterfy-automatic-rostering-api-openapi.yml
  format: yaml
  label: Rosterfy Automatic Rostering API
  slug: rosterfy-automatic-rostering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-automatic-rostering-api-openapi.yml
- filename: rosterfy-blog-module-api-openapi.yml
  format: yaml
  label: Rosterfy Blog Module API
  slug: rosterfy-blog-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-blog-module-api-openapi.yml
- filename: rosterfy-certificate-module-api-openapi.yml
  format: yaml
  label: Rosterfy Certificate Module API
  slug: rosterfy-certificate-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-certificate-module-api-openapi.yml
- filename: rosterfy-event-module-api-openapi.yml
  format: yaml
  label: Rosterfy Event Module API
  slug: rosterfy-event-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-event-module-api-openapi.yml
- filename: rosterfy-form-module-api-openapi.yml
  format: yaml
  label: Rosterfy Form Module API
  slug: rosterfy-form-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-form-module-api-openapi.yml
- filename: rosterfy-headcount-module-api-openapi.yml
  format: yaml
  label: Rosterfy Headcount Module API
  slug: rosterfy-headcount-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-headcount-module-api-openapi.yml
- filename: rosterfy-inventory-module-api-openapi.yml
  format: yaml
  label: Rosterfy Inventory Module API
  slug: rosterfy-inventory-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-inventory-module-api-openapi.yml
- filename: rosterfy-me-module-api-openapi.yml
  format: yaml
  label: Rosterfy Me Module API
  slug: rosterfy-me-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-me-module-api-openapi.yml
- filename: rosterfy-report-module-api-openapi.yml
  format: yaml
  label: Rosterfy Report Module API
  slug: rosterfy-report-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-report-module-api-openapi.yml
- filename: rosterfy-reward-point-api-openapi.yml
  format: yaml
  label: Rosterfy Reward Point API
  slug: rosterfy-reward-point-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-reward-point-api-openapi.yml
- filename: rosterfy-role-offer-module-api-openapi.yml
  format: yaml
  label: Rosterfy Role Offer Module API
  slug: rosterfy-role-offer-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-role-offer-module-api-openapi.yml
- filename: rosterfy-shift-module-api-openapi.yml
  format: yaml
  label: Rosterfy Shift Module API
  slug: rosterfy-shift-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-shift-module-api-openapi.yml
- filename: rosterfy-training-module-api-openapi.yml
  format: yaml
  label: Rosterfy Training Module API
  slug: rosterfy-training-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-training-module-api-openapi.yml
- filename: rosterfy-user-module-api-openapi.yml
  format: yaml
  label: Rosterfy User Module API
  slug: rosterfy-user-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-user-module-api-openapi.yml
- filename: rosterfy-utilities-api-openapi.yml
  format: yaml
  label: Rosterfy Utilities API
  slug: rosterfy-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rosterfy/openapi/rosterfy-utilities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "starfieldtech.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rosterfy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - hubspot
  - microsoft
  - twilio
  - zoom
hosts:
- cert_expires: Mar  5 00:13:27 2027 GMT
  host: www.rosterfy.com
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
name: Rosterfy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rosterfy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rosterfy
provider_slug: rosterfy
slug: rosterfy-domain-security
source_filename: rosterfy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rosterfy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 00:13:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rosterfy.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"starfieldtech.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - twilio\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rosterfy/security/rosterfy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Volunteer Management
- Non-Profit
- Cities
- Event
- Scheduling
- Artificial Intelligence
- Compliance
---
