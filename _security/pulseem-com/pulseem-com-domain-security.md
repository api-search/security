---
api_specs:
- filename: pulseem-com-accountsapi-api-openapi.yml
  format: yaml
  label: Pulseem Accounts API
  slug: pulseem-com-accountsapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulseem-com/openapi/pulseem-com-accountsapi-api-openapi.yml
- filename: pulseem-com-clientstatusapi-api-openapi.yml
  format: yaml
  label: Pulseem Client Status API
  slug: pulseem-com-clientstatusapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulseem-com/openapi/pulseem-com-clientstatusapi-api-openapi.yml
- filename: pulseem-com-emailapi-api-openapi.yml
  format: yaml
  label: Pulseem Email API
  slug: pulseem-com-emailapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulseem-com/openapi/pulseem-com-emailapi-api-openapi.yml
- filename: pulseem-com-smsapi-api-openapi.yml
  format: yaml
  label: Pulseem Sms API
  slug: pulseem-com-smsapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulseem-com/openapi/pulseem-com-smsapi-api-openapi.yml
- filename: pulseem-com-whatsappapi-api-openapi.yml
  format: yaml
  label: Pulseem Whatsapp API
  slug: pulseem-com-whatsappapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulseem-com/openapi/pulseem-com-whatsappapi-api-openapi.yml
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
  domain: pulseem.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - globalsign
  - google
  - openai
hosts:
- cert_expires: May 19 09:14:38 2027 GMT
  host: pulseem.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 23 11:49:52 2027 GMT
  host: site.pulseem.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 06:02:07 2027 GMT
  host: api.pulseem.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pulseem Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pulseem, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pulseem
provider_slug: pulseem-com
slug: pulseem-com-domain-security
source_filename: pulseem-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pulseem.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 19 09:14:38 2027 GMT\n  hsts: false\n- host: site.pulseem.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 11:49:52 2027 GMT\n  hsts: false\n- host: api.pulseem.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 27 06:02:07 2027 GMT\n  hsts: null\ndomains:\n- domain: pulseem.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - globalsign\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pulseem-com/security/pulseem-com-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Marketing
- Communications
- Software-as-a-Service
- Email
- SMS
---
