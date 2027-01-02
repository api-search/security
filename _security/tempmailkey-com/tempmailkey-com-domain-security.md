---
api_specs:
- filename: tempmailkey-com-domains-api-openapi.yml
  format: yaml
  label: Tempmailkey Domains API
  slug: tempmailkey-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-domains-api-openapi.yml
- filename: tempmailkey-com-health-api-openapi.yml
  format: yaml
  label: Tempmailkey Health API
  slug: tempmailkey-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-health-api-openapi.yml
- filename: tempmailkey-com-inbox-api-openapi.yml
  format: yaml
  label: Tempmailkey Inbox API
  slug: tempmailkey-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-inbox-api-openapi.yml
- filename: tempmailkey-com-limits-api-openapi.yml
  format: yaml
  label: Tempmailkey Limits API
  slug: tempmailkey-com-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-limits-api-openapi.yml
- filename: tempmailkey-com-messages-api-openapi.yml
  format: yaml
  label: Tempmailkey Messages API
  slug: tempmailkey-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-messages-api-openapi.yml
- filename: tempmailkey-com-openapi-json-api-openapi.yml
  format: yaml
  label: Tempmailkey Openapi.json API
  slug: tempmailkey-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-openapi-json-api-openapi.yml
- filename: tempmailkey-com-paid-api-api-openapi.yml
  format: yaml
  label: Tempmailkey Paid API
  slug: tempmailkey-com-paid-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-paid-api-api-openapi.yml
- filename: tempmailkey-com-tempmailkey-api-api-openapi.yml
  format: yaml
  label: Tempmailkey Tempmailkey API
  slug: tempmailkey-com-tempmailkey-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempmailkey-com/openapi/tempmailkey-com-tempmailkey-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tempmailkey.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 25 08:39:15 2027 GMT
  host: tempmailkey.com
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tempmailkey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tempmailkey, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tempmailkey
provider_slug: tempmailkey-com
slug: tempmailkey-com-domain-security
source_filename: tempmailkey-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tempmailkey.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:39:15 2027 GMT\n  hsts: false\ndomains:\n- domain: tempmailkey.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tempmailkey-com/security/tempmailkey-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email
- Temporary
- Privacy
- API
- Free
---
