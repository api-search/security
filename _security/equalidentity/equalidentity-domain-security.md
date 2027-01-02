---
api_specs:
- filename: equalidentity-business-api-openapi.yml
  format: yaml
  label: Equalidentity Business API
  slug: equalidentity-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equalidentity/openapi/equalidentity-business-api-openapi.yml
- filename: equalidentity-ie-api-openapi.yml
  format: yaml
  label: Equalidentity Ie API
  slug: equalidentity-ie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equalidentity/openapi/equalidentity-ie-api-openapi.yml
- filename: equalidentity-new-endpoint-1-api-openapi.yml
  format: yaml
  label: Equalidentity New Endpoint 1 API
  slug: equalidentity-new-endpoint-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equalidentity/openapi/equalidentity-new-endpoint-1-api-openapi.yml
- filename: equalidentity-new-endpoint-api-openapi.yml
  format: yaml
  label: Equalidentity New Endpoint API
  slug: equalidentity-new-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equalidentity/openapi/equalidentity-new-endpoint-api-openapi.yml
- filename: equalidentity-sdk-api-openapi.yml
  format: yaml
  label: Equalidentity SDK API
  slug: equalidentity-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equalidentity/openapi/equalidentity-sdk-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 iodef "mailto:security@equal.in"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: equal.in
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: May  5 23:59:59 2027 GMT
  host: equal.in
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
name: Equalidentity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Equalidentity, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Equalidentity
provider_slug: equalidentity
slug: equalidentity-domain-security
source_filename: equalidentity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: equal.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: equal.in\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@equal.in\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/equalidentity/security/equalidentity-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Sharing
- Financial Services
- Employee Verification
- Identity Verification
- Account Aggregator
- AI Analytics
---
