---
api_specs:
- filename: skyprep-com-openapi-generated.yml
  format: yaml
  label: SkyPrep API
  slug: skyprep-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyprep-com/openapi/_ae-authored/skyprep-com-openapi-generated.yml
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
  domain: skyprep.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Mar  8 05:01:37 2027 GMT
  host: skyprep.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SkyPrep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SkyPrep, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SkyPrep
provider_slug: skyprep-com
slug: skyprep-com-domain-security
source_filename: skyprep-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skyprep.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 05:01:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: skyprep.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skyprep-com/security/skyprep-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- LMS
- Employee Onboarding
- Compliance Training
- Customer Training
- Partner Enablement
- Course Monetization
- AI Authoring
- Multi-Tenant
---
