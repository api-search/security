---
api_specs:
- filename: uniper-care-openapi-generated.yml
  format: yaml
  label: Uniper Care API
  slug: uniper-care-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniper-care/openapi/_ae-authored/uniper-care-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unipercare.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - zendesk
  - zoom
hosts:
- cert_expires: Mar 16 19:39:18 2027 GMT
  host: unipercare.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Uniper Care Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Uniper Care, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Uniper Care
provider_slug: uniper-care
slug: uniper-care-domain-security
source_filename: uniper-care-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unipercare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 19:39:18 2027 GMT\n  hsts: false\ndomains:\n- domain: unipercare.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - zendesk\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uniper-care/security/uniper-care-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Healthcare
- Aging
- Senior Care
- Social Connection
- Telehealth
- Health Plans
- Wellness
---
