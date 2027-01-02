---
api_specs:
- filename: kviria-com-account-api-openapi.yml
  format: yaml
  label: Kviria Account API
  slug: kviria-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kviria-com/openapi/kviria-com-account-api-openapi.yml
- filename: kviria-com-agent-api-openapi.yml
  format: yaml
  label: Kviria Agent API
  slug: kviria-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kviria-com/openapi/kviria-com-agent-api-openapi.yml
- filename: kviria-com-healthz-api-openapi.yml
  format: yaml
  label: Kviria Healthz API
  slug: kviria-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kviria-com/openapi/kviria-com-healthz-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kviria.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 01:33:46 2027 GMT
  host: kviria.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Mar  8 01:51:03 2027 GMT
  host: api.kviria.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kviria Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kviria, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Kviria
provider_slug: kviria-com
slug: kviria-com-domain-security
source_filename: kviria-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kviria.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 01:33:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.kviria.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 01:51:03 2027 GMT\n  hsts: null\ndomains:\n- domain: kviria.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kviria-com/security/kviria-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- location understanding
- AI Agents
- Privacy
---
