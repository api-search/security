---
api_specs:
- filename: vega-cloud-clients-api-openapi.yml
  format: yaml
  label: Vega Cloud Clients API
  slug: vega-cloud-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vega-cloud/openapi/vega-cloud-clients-api-openapi.yml
- filename: vega-cloud-expiration-api-openapi.yml
  format: yaml
  label: Vega Cloud Expiration API
  slug: vega-cloud-expiration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vega-cloud/openapi/vega-cloud-expiration-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vegacloud.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - slack
hosts:
- cert_expires: Jun  4 07:59:53 2027 GMT
  host: www.vegacloud.io
  hsts: false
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
name: Vega Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vega Cloud, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Vega Cloud
provider_slug: vega-cloud
slug: vega-cloud-domain-security
source_filename: vega-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vegacloud.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 07:59:53 2027 GMT\n  hsts: false\ndomains:\n- domain: vegacloud.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vega-cloud/security/vega-cloud-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- FinOps
- Cloud Cost Management
- Cloud Optimization
- Multi-Cloud
- Software-as-a-Service
---
