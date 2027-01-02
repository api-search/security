---
api_specs:
- filename: hypr-analytics-api-openapi.yml
  format: yaml
  label: HYPR Analytics API
  slug: hypr-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypr/openapi/hypr-analytics-api-openapi.yml
- filename: hypr-control-center-api-openapi.yml
  format: yaml
  label: HYPR Control Center API
  slug: hypr-control-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypr/openapi/hypr-control-center-api-openapi.yml
- filename: hypr-fido-api-api-openapi.yml
  format: yaml
  label: HYPR FIDO API
  slug: hypr-fido-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypr/openapi/hypr-fido-api-api-openapi.yml
- filename: hypr-fido2-rp-api-api-openapi.yml
  format: yaml
  label: HYPR FIDO2 RP API
  slug: hypr-fido2-rp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypr/openapi/hypr-fido2-rp-api-api-openapi.yml
- filename: hypr-radius-api-openapi.yml
  format: yaml
  label: HYPR RADIUS API
  slug: hypr-radius-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypr/openapi/hypr-radius-api-openapi.yml
- filename: hypr-rp-applications-api-openapi.yml
  format: yaml
  label: HYPR RP Applications API
  slug: hypr-rp-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypr/openapi/hypr-rp-applications-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hypr.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 13:34:22 2027 GMT
  host: www.hypr.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 10:01:34 2027 GMT
  host: apidocs.hypr.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HYPR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HYPR, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: HYPR
provider_slug: hypr
slug: hypr-domain-security
source_filename: hypr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hypr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 13:34:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.hypr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 10:01:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hypr.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hypr/security/hypr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Identity
- Passwordless
- Authentication
- FIDO
- Security
---
