---
api_specs:
- filename: return-path-account-services-api-openapi.yml
  format: yaml
  label: Return Path Account Services API
  slug: return-path-account-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/return-path/openapi/return-path-account-services-api-openapi.yml
- filename: return-path-apps-integrations-api-openapi.yml
  format: yaml
  label: Return Path Apps & Integrations API
  slug: return-path-apps-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/return-path/openapi/return-path-apps-integrations-api-openapi.yml
- filename: return-path-certification-api-openapi.yml
  format: yaml
  label: Return Path Certification API
  slug: return-path-certification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/return-path/openapi/return-path-certification-api-openapi.yml
- filename: return-path-competitive-intel-api-openapi.yml
  format: yaml
  label: Return Path Competitive Intel API
  slug: return-path-competitive-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/return-path/openapi/return-path-competitive-intel-api-openapi.yml
- filename: return-path-engagement-api-openapi.yml
  format: yaml
  label: Return Path Engagement API
  slug: return-path-engagement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/return-path/openapi/return-path-engagement-api-openapi.yml
- filename: return-path-inbox-placement-api-openapi.yml
  format: yaml
  label: Return Path Inbox Placement API
  slug: return-path-inbox-placement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/return-path/openapi/return-path-inbox-placement-api-openapi.yml
- filename: return-path-infrastructure-dmarc-api-openapi.yml
  format: yaml
  label: Return Path Infrastructure (DMARC) API
  slug: return-path-infrastructure-dmarc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/return-path/openapi/return-path-infrastructure-dmarc-api-openapi.yml
- filename: return-path-legacy-api-1-0-api-openapi.yml
  format: yaml
  label: Return Path Legacy API (1.0) API
  slug: return-path-legacy-api-1-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/return-path/openapi/return-path-legacy-api-1-0-api-openapi.yml
- filename: return-path-list-validation-api-openapi.yml
  format: yaml
  label: Return Path List Validation API
  slug: return-path-list-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/return-path/openapi/return-path-list-validation-api-openapi.yml
- filename: return-path-reputation-api-openapi.yml
  format: yaml
  label: Return Path Reputation API
  slug: return-path-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/return-path/openapi/return-path-reputation-api-openapi.yml
- filename: return-path-view-time-optimization-api-openapi.yml
  format: yaml
  label: Return Path View Time Optimization API
  slug: return-path-view-time-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/return-path/openapi/return-path-view-time-optimization-api-openapi.yml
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
  domain: returnpath.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: validity.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - postman
hosts:
- cert_expires: Jan 27 11:00:17 2027 GMT
  host: www.returnpath.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 22:23:13 2027 GMT
  host: developer.everest.validity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 25 06:52:07 2027 GMT
  host: api.everest.validity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Return Path Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Return Path, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Return Path
provider_slug: return-path
slug: return-path-domain-security
source_filename: return-path-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.returnpath.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 11:00:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.everest.validity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 22:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.everest.validity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 25 06:52:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: returnpath.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: validity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/return-path/security/return-path-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- MarTech
- Email
- Email Deliverability
- Email Marketing
- Sender Reputation
- Inbox Placement
- Deliverability
- DMARC
- Email Authentication
- Email Verification
- Analytics
---
