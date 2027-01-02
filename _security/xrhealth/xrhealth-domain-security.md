---
api_specs:
- filename: xrhealth-auth-api-openapi.yml
  format: yaml
  label: XRHealth Auth API
  slug: xrhealth-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xrhealth/openapi/xrhealth-auth-api-openapi.yml
- filename: xrhealth-me-api-openapi.yml
  format: yaml
  label: XRHealth Me API
  slug: xrhealth-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xrhealth/openapi/xrhealth-me-api-openapi.yml
- filename: xrhealth-openapi-json-api-openapi.yml
  format: yaml
  label: XRHealth Openapi.json API
  slug: xrhealth-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xrhealth/openapi/xrhealth-openapi-json-api-openapi.yml
- filename: xrhealth-well-known-api-openapi.yml
  format: yaml
  label: XRHealth .well Known API
  slug: xrhealth-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xrhealth/openapi/xrhealth-well-known-api-openapi.yml
- filename: xrhealth-xrhealth-platform-api-api-openapi.yml
  format: yaml
  label: XRHealth XRHealth Platform API
  slug: xrhealth-xrhealth-platform-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xrhealth/openapi/xrhealth-xrhealth-platform-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: xr.health
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 13 06:05:24 2027 GMT
  host: www.xr.health
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 17:53:10 2027 GMT
  host: developer.xr.health
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  9 00:58:58 2027 GMT
  host: api.xr.health
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: XRHealth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XRHealth, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: XRHealth
provider_slug: xrhealth
slug: xrhealth-domain-security
source_filename: xrhealth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.xr.health\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:05:24 2027 GMT\n  hsts: false\n- host: developer.xr.health\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 17:53:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.xr.health\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 00:58:58 2027 GMT\n  hsts: null\ndomains:\n- domain: xr.health\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xrhealth/security/xrhealth-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Health
- Digital Health
- Telehealth
- Virtual Reality
- Extended Reality
- Medical Devices
- Rehabilitation
- Mental Health
- Patient Authentication
- Healthcare
---
