---
api_specs:
- filename: dumpstercontrols-io-customers-api-openapi.yml
  format: yaml
  label: Dumpster Controls Customers API
  slug: dumpstercontrols-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dumpstercontrols-io/openapi/dumpstercontrols-io-customers-api-openapi.yml
- filename: dumpstercontrols-io-estimates-api-openapi.yml
  format: yaml
  label: Dumpster Controls Estimates API
  slug: dumpstercontrols-io-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dumpstercontrols-io/openapi/dumpstercontrols-io-estimates-api-openapi.yml
- filename: dumpstercontrols-io-junk-jobs-api-openapi.yml
  format: yaml
  label: Dumpster Controls Junk Jobs API
  slug: dumpstercontrols-io-junk-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dumpstercontrols-io/openapi/dumpstercontrols-io-junk-jobs-api-openapi.yml
- filename: dumpstercontrols-io-leads-api-openapi.yml
  format: yaml
  label: Dumpster Controls Leads API
  slug: dumpstercontrols-io-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dumpstercontrols-io/openapi/dumpstercontrols-io-leads-api-openapi.yml
- filename: dumpstercontrols-io-orders-api-openapi.yml
  format: yaml
  label: Dumpster Controls Orders API
  slug: dumpstercontrols-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dumpstercontrols-io/openapi/dumpstercontrols-io-orders-api-openapi.yml
- filename: dumpstercontrols-io-sizes-api-openapi.yml
  format: yaml
  label: Dumpster Controls Sizes API
  slug: dumpstercontrols-io-sizes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dumpstercontrols-io/openapi/dumpstercontrols-io-sizes-api-openapi.yml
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
  domain: dumpstercontrols.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: supabase.co
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 07:08:53 2027 GMT
  host: dumpstercontrols.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 14:22:32 2027 GMT
  host: gcwyoiihrupbfqqlcurh.supabase.co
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
name: Dumpster Controls Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dumpster Controls, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dumpster Controls
provider_slug: dumpstercontrols-io
slug: dumpstercontrols-io-domain-security
source_filename: dumpstercontrols-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dumpstercontrols.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:08:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: gcwyoiihrupbfqqlcurh.supabase.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 14:22:32 2027 GMT\n  hsts: null\ndomains:\n- domain: dumpstercontrols.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: supabase.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dumpstercontrols-io/security/dumpstercontrols-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Dumpster Controls
- Waste Management
- Software-as-a-Service
- Logistics
- Free Software
---
