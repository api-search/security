---
api_specs:
- filename: minded-api-reference-openapi-generated.yml
  format: yaml
  label: Minded API reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minded/openapi/_ae-authored/minded-api-reference-openapi-generated.yml
- filename: minded-core-openapi-generated.yml
  format: yaml
  label: Minded core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minded/openapi/_ae-authored/minded-core-openapi-generated.yml
- filename: minded-developers-openapi-generated.yml
  format: yaml
  label: Minded Developers API
  slug: developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minded/openapi/_ae-authored/minded-developers-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: minded.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - twilio
hosts:
- cert_expires: Jan 27 19:39:24 2027 GMT
  host: www.minded.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Minded Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Minded, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Minded
provider_slug: minded
slug: minded-domain-security
source_filename: minded-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.minded.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:39:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: minded.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/minded/security/minded-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Automation
- Software-as-a-Service
- Enterprise
- Productivity
---
