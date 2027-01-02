---
api_specs:
- filename: smstunnel-io-account-api-openapi.yml
  format: yaml
  label: SMSTunnel Account API
  slug: smstunnel-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-account-api-openapi.yml
- filename: smstunnel-io-other-tools-formats-api-openapi.yml
  format: yaml
  label: SMSTunnel Other tools' formats API
  slug: smstunnel-io-other-tools-formats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-other-tools-formats-api-openapi.yml
- filename: smstunnel-io-phones-api-openapi.yml
  format: yaml
  label: SMSTunnel Phones API
  slug: smstunnel-io-phones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-phones-api-openapi.yml
- filename: smstunnel-io-received-texts-api-openapi.yml
  format: yaml
  label: SMSTunnel Received texts API
  slug: smstunnel-io-received-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-received-texts-api-openapi.yml
- filename: smstunnel-io-scheduled-texts-api-openapi.yml
  format: yaml
  label: SMSTunnel Scheduled texts API
  slug: smstunnel-io-scheduled-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-scheduled-texts-api-openapi.yml
- filename: smstunnel-io-texts-api-openapi.yml
  format: yaml
  label: SMSTunnel Texts API
  slug: smstunnel-io-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-texts-api-openapi.yml
- filename: smstunnel-io-twilio-compatible-api-openapi.yml
  format: yaml
  label: SMSTunnel Twilio Compatible API
  slug: smstunnel-io-twilio-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smstunnel-io/openapi/smstunnel-io-twilio-compatible-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smstunnel.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 02:37:12 2027 GMT
  host: smstunnel.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SMSTunnel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SMSTunnel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SMSTunnel
provider_slug: smstunnel-io
slug: smstunnel-io-domain-security
source_filename: smstunnel-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smstunnel.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 02:37:12 2027 GMT\n  hsts: false\ndomains:\n- domain: smstunnel.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smstunnel-io/security/smstunnel-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- SMS
- Messaging
- Encryption
- Free Tier
- Company
---
