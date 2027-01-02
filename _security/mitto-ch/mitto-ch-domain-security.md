---
api_specs:
- filename: mitto-ch-apis-api-openapi.yml
  format: yaml
  label: Mitto APIs API
  slug: mitto-ch-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mitto-ch/openapi/mitto-ch-apis-api-openapi.yml
- filename: mitto-ch-autoreplyconfigs-api-openapi.yml
  format: yaml
  label: Mitto Auto Reply Configs API
  slug: mitto-ch-autoreplyconfigs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mitto-ch/openapi/mitto-ch-autoreplyconfigs-api-openapi.yml
- filename: mitto-ch-customers-api-openapi.yml
  format: yaml
  label: Mitto Customers API
  slug: mitto-ch-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mitto-ch/openapi/mitto-ch-customers-api-openapi.yml
- filename: mitto-ch-mitto-api-api-openapi.yml
  format: yaml
  label: Mitto Mitto API
  slug: mitto-ch-mitto-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mitto-ch/openapi/mitto-ch-mitto-api-api-openapi.yml
- filename: mitto-ch-statistic-api-openapi.yml
  format: yaml
  label: Mitto Statistic API
  slug: mitto-ch-statistic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mitto-ch/openapi/mitto-ch-statistic-api-openapi.yml
- filename: mitto-ch-webhooks-api-openapi.yml
  format: yaml
  label: Mitto Webhooks API
  slug: mitto-ch-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mitto-ch/openapi/mitto-ch-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mitto.ch
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mittoapi.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 08:05:33 2027 GMT
  host: www.mitto.ch
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 22:14:35 2027 GMT
  host: documentation.mitto.ch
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
- cert_expires: Feb  1 10:11:27 2027 GMT
  host: messaging.mittoapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mitto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mitto, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mitto
provider_slug: mitto-ch
slug: mitto-ch-domain-security
source_filename: mitto-ch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mitto.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:05:33 2027 GMT\n  hsts: false\n- host: documentation.mitto.ch\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 22:14:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: messaging.mittoapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 10:11:27 2027 GMT\n  hsts: null\ndomains:\n- domain: mitto.ch\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mittoapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mitto-ch/security/mitto-ch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Messaging
- Omnichannel
- Communications
- Enterprise
---
