---
api_specs:
- filename: geotab-authentication-api-openapi.yml
  format: yaml
  label: Geotab Authentication API
  slug: geotab-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geotab/openapi/geotab-authentication-api-openapi.yml
- filename: geotab-invalid-records-api-openapi.yml
  format: yaml
  label: Geotab Invalid Records API
  slug: geotab-invalid-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geotab/openapi/geotab-invalid-records-api-openapi.yml
- filename: geotab-records-api-openapi.yml
  format: yaml
  label: Geotab Records API
  slug: geotab-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geotab/openapi/geotab-records-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:it@geotab.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: geotab.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - docusign
  - google
  - openai
  - twilio
hosts:
- cert_expires: May 23 23:59:59 2027 GMT
  host: www.geotab.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 23 23:59:59 2027 GMT
  host: developers.geotab.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 23 23:59:59 2027 GMT
  host: my.geotab.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Geotab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Geotab, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Geotab
provider_slug: geotab
slug: geotab-domain-security
source_filename: geotab-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.geotab.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 23:59:59 2027 GMT\n  hsts: null\n- host: developers.geotab.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: my.geotab.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: geotab.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:it@geotab.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - google\n\
  \  - openai\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geotab/security/geotab-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Fleet Management
- Telematics
- Vehicle Tracking
- ELD Compliance
- Driver Behavior
- Fuel Monitoring
- Route Optimization
- GPS Tracking
- IoT
---
