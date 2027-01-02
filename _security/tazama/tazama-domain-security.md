---
api_specs:
- filename: tazama-health-api-openapi.yml
  format: yaml
  label: Tazama Health API
  slug: tazama-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tazama/openapi/tazama-health-api-openapi.yml
- filename: tazama-transaction-evaluation-api-openapi.yml
  format: yaml
  label: Tazama Transaction Evaluation API
  slug: tazama-transaction-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tazama/openapi/tazama-transaction-evaluation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tazama.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 04:11:38 2027 GMT
  host: tazama.org
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tazama Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tazama, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tazama
provider_slug: tazama
slug: tazama-domain-security
source_filename: tazama-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tazama.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 04:11:38 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: tazama.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tazama/security/tazama-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Technology
- Fraud Prevention
- AML
- Linux Foundation
- Open Source
- Transaction Monitoring
- ISO 20022
- Real-Time
---
