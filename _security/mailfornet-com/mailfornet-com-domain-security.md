---
api_specs:
- filename: mailfornet-com-account-api-openapi.yml
  format: yaml
  label: Mailfornet Account API
  slug: mailfornet-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailfornet-com/openapi/mailfornet-com-account-api-openapi.yml
- filename: mailfornet-com-inboxes-api-openapi.yml
  format: yaml
  label: Mailfornet Inboxes API
  slug: mailfornet-com-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailfornet-com/openapi/mailfornet-com-inboxes-api-openapi.yml
- filename: mailfornet-com-messages-api-openapi.yml
  format: yaml
  label: Mailfornet Messages API
  slug: mailfornet-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailfornet-com/openapi/mailfornet-com-messages-api-openapi.yml
- filename: mailfornet-com-webhooks-api-openapi.yml
  format: yaml
  label: Mailfornet Webhooks API
  slug: mailfornet-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailfornet-com/openapi/mailfornet-com-webhooks-api-openapi.yml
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
  domain: mailfornet.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 07:33:36 2027 GMT
  host: mailfornet.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 08:49:38 2027 GMT
  host: api.mailfornet.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mailfornet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mailfornet, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mailfornet
provider_slug: mailfornet-com
slug: mailfornet-com-domain-security
source_filename: mailfornet-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mailfornet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 07:33:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.mailfornet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:49:38 2027 GMT\n  hsts: null\ndomains:\n- domain: mailfornet.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mailfornet-com/security/mailfornet-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Temporary Email
- Disposable Email
- Email Verification
- Privacy
- Developer API
---
