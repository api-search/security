---
api_specs:
- filename: scrive-access-control-api-openapi.yml
  format: yaml
  label: Scrive Access Control API
  slug: scrive-access-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrive/openapi/scrive-access-control-api-openapi.yml
- filename: scrive-attachments-api-openapi.yml
  format: yaml
  label: Scrive Attachments API
  slug: scrive-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrive/openapi/scrive-attachments-api-openapi.yml
- filename: scrive-callbacks-api-openapi.yml
  format: yaml
  label: Scrive Callbacks API
  slug: scrive-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrive/openapi/scrive-callbacks-api-openapi.yml
- filename: scrive-documents-api-openapi.yml
  format: yaml
  label: Scrive Documents API
  slug: scrive-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrive/openapi/scrive-documents-api-openapi.yml
- filename: scrive-e-id-authentication-api-openapi.yml
  format: yaml
  label: Scrive e-ID Authentication API
  slug: scrive-e-id-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrive/openapi/scrive-e-id-authentication-api-openapi.yml
- filename: scrive-monitor-api-openapi.yml
  format: yaml
  label: Scrive Monitor API
  slug: scrive-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrive/openapi/scrive-monitor-api-openapi.yml
- filename: scrive-signing-api-openapi.yml
  format: yaml
  label: Scrive Signing API
  slug: scrive-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrive/openapi/scrive-signing-api-openapi.yml
- filename: scrive-templates-api-openapi.yml
  format: yaml
  label: Scrive Templates API
  slug: scrive-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrive/openapi/scrive-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "telia.com"
  - 0 issue "telia.fi"
  - 0 issue "telia.se"
  - 0 iodef "mailto:oi@scrive.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scrive.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Mar  3 01:12:11 2027 GMT
  host: www.scrive.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 20:34:18 2027 GMT
  host: apidocs.scrive.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 11 23:59:59 2027 GMT
  host: scrive.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Scrive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scrive, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Scrive
provider_slug: scrive
slug: scrive-domain-security
source_filename: scrive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.scrive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:12:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: apidocs.scrive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:34:18 2027 GMT\n  hsts: false\n- host: scrive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: scrive.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"telia.com\"\n  - 0 issue \"telia.fi\"\n  - 0 issue \"telia.se\"\n  - 0 iodef \"mailto:oi@scrive.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - facebook\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrive/security/scrive-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Signature
- Digital Identity
- eID
- BankID
- MitID
- Nordic
- Document Workflow
---
