---
api_specs:
- filename: squaredup-com-openapi-generated.yml
  format: yaml
  label: squaredup-com API
  slug: squaredup-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squaredup-com/openapi/_ae-authored/squaredup-com-openapi-generated.yml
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
  domain: squaredup.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - stripe
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "globalsign.com"
  - 0 issue "sectigo.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vercel.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - docusign
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 25 15:09:02 2027 GMT
  host: squaredup.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 25 03:47:19 2027 GMT
  host: vercel.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: squaredup-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for squaredup-com, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: squaredup-com
provider_slug: squaredup-com
slug: squaredup-com-domain-security
source_filename: squaredup-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: squaredup.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 15:09:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: vercel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 03:47:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: squaredup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vercel.com\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/squaredup-com/security/squaredup-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Observability
- Dashboards
- Monitoring
- IT Operations
- Software-as-a-Service
- B2B
---
