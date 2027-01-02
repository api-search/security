---
api_specs:
- filename: whatfix-analytics-api-openapi.yml
  format: yaml
  label: Whatfix Analytics API
  slug: whatfix-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatfix/openapi/whatfix-analytics-api-openapi.yml
- filename: whatfix-content-api-openapi.yml
  format: yaml
  label: Whatfix Content API
  slug: whatfix-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatfix/openapi/whatfix-content-api-openapi.yml
- filename: whatfix-end-users-api-openapi.yml
  format: yaml
  label: Whatfix End Users API
  slug: whatfix-end-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatfix/openapi/whatfix-end-users-api-openapi.yml
- filename: whatfix-reports-api-openapi.yml
  format: yaml
  label: Whatfix Reports API
  slug: whatfix-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatfix/openapi/whatfix-reports-api-openapi.yml
- filename: whatfix-segments-api-openapi.yml
  format: yaml
  label: Whatfix Segments API
  slug: whatfix-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatfix/openapi/whatfix-segments-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: whatfix.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: May  1 11:41:58 2027 GMT
  host: whatfix.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.whatfix.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Whatfix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Whatfix, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Whatfix
provider_slug: whatfix
slug: whatfix-domain-security
source_filename: whatfix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whatfix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 11:41:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.whatfix.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: whatfix.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whatfix/security/whatfix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Digital Adoption
- In-App Guidance
- Onboarding
- Analytics
- Self-Help
---
