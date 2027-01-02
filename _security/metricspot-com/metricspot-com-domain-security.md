---
api_specs:
- filename: metricspot-com-audits-api-openapi.yml
  format: yaml
  label: MetricSpot Audits API
  slug: metricspot-com-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metricspot-com/openapi/metricspot-com-audits-api-openapi.yml
- filename: metricspot-com-pdfs-api-openapi.yml
  format: yaml
  label: MetricSpot Pdfs API
  slug: metricspot-com-pdfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metricspot-com/openapi/metricspot-com-pdfs-api-openapi.yml
- filename: metricspot-com-public-api-openapi.yml
  format: yaml
  label: MetricSpot Public API
  slug: metricspot-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metricspot-com/openapi/metricspot-com-public-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: metricspot.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  2 05:25:41 2027 GMT
  host: metricspot.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 05:25:35 2027 GMT
  host: app.metricspot.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MetricSpot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MetricSpot, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MetricSpot
provider_slug: metricspot-com
slug: metricspot-com-domain-security
source_filename: metricspot-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: metricspot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:25:41 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: app.metricspot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 05:25:35 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: metricspot.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/metricspot-com/security/metricspot-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SEO
- AI‑readability
- Digital marketing agencies
- Freelancers
- In‑house teams
- Resellers
- Audit tool
---
