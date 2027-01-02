---
api_specs:
- filename: verizon-accounts-api-openapi.yml
  format: yaml
  label: Verizon Accounts API
  slug: verizon-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verizon/openapi/verizon-accounts-api-openapi.yml
- filename: verizon-callbacks-api-openapi.yml
  format: yaml
  label: Verizon Callbacks API
  slug: verizon-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verizon/openapi/verizon-callbacks-api-openapi.yml
- filename: verizon-devices-api-openapi.yml
  format: yaml
  label: Verizon Devices API
  slug: verizon-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verizon/openapi/verizon-devices-api-openapi.yml
- filename: verizon-session-api-openapi.yml
  format: yaml
  label: Verizon Session API
  slug: verizon-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verizon/openapi/verizon-session-api-openapi.yml
- filename: verizon-sms-api-openapi.yml
  format: yaml
  label: Verizon SMS API
  slug: verizon-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verizon/openapi/verizon-sms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: verizon.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: May 28 23:59:59 2027 GMT
  host: www.verizon.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 23:59:59 2027 GMT
  host: developers.verizon.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 19 23:59:59 2027 GMT
  host: thingspace.verizon.com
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
name: Verizon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Verizon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Verizon
provider_slug: verizon
slug: verizon-domain-security
source_filename: verizon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.verizon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.verizon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: thingspace.verizon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: verizon.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n\
  \  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verizon/security/verizon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Wireless
- Telecommunications
- IoT
- 5G
- Enterprise
- Network APIs
- Fortune 100
---
