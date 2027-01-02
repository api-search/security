---
api_specs:
- filename: midokura-service-operator-openapi-generated.yml
  format: yaml
  label: Midokura service operator API
  slug: service-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midokura/openapi/_ae-authored/midokura-service-operator-openapi-generated.yml
- filename: midokura-v25.1.2-openapi-generated.yml
  format: yaml
  label: Midokura v25.1.2 API
  slug: v25.1.2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/midokura/openapi/_ae-authored/midokura-v25.1.2-openapi-generated.yml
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
  domain: midokura.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - slack
hosts:
- cert_expires: Mar  3 02:29:47 2027 GMT
  host: docs.midokura.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Midokura Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Midokura, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Midokura
provider_slug: midokura
slug: midokura-domain-security
source_filename: midokura-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.midokura.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 02:29:47 2027 GMT\n  hsts: false\ndomains:\n- domain: midokura.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - slack\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/midokura/security/midokura-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- GPU
- Artificial Intelligence
- HPC
- Cloud
---
