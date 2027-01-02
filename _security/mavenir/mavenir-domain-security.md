---
api_specs:
- filename: mavenir-onetoonecall-api-openapi.yml
  format: yaml
  label: Mavenir One To One Call API
  slug: mavenir-onetoonecall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mavenir/openapi/mavenir-onetoonecall-api-openapi.yml
- filename: mavenir-push-token-api-openapi.yml
  format: yaml
  label: Mavenir Push Token API
  slug: mavenir-push-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mavenir/openapi/mavenir-push-token-api-openapi.yml
- filename: mavenir-racm-api-openapi.yml
  format: yaml
  label: Mavenir RACM API
  slug: mavenir-racm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mavenir/openapi/mavenir-racm-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mavenir.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar  1 02:49:29 2027 GMT
  host: www.mavenir.com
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
name: Mavenir Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mavenir, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Mavenir
provider_slug: mavenir
slug: mavenir-domain-security
source_filename: mavenir-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mavenir.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 02:49:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mavenir.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mavenir/security/mavenir-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Telecommunications
- United States
- Network Vendor
- Network APIs
- CAMARA
- Open Gateway
- BSS
- OSS
- TM Forum
- Open RAN
- 5G
- IMS
- Messaging
- Network Exposure Function
- Standards
---
