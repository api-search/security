---
api_specs:
- filename: enterprise-products-partners-operations-api-openapi.yml
  format: yaml
  label: Enterprise Products Partners Operations API
  slug: enterprise-products-partners-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enterprise-products-partners/openapi/enterprise-products-partners-operations-api-openapi.yml
- filename: enterprise-products-partners-pipelines-api-openapi.yml
  format: yaml
  label: Enterprise Products Partners Pipelines API
  slug: enterprise-products-partners-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enterprise-products-partners/openapi/enterprise-products-partners-pipelines-api-openapi.yml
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
  domain: enterpriseproducts.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: www.enterpriseproducts.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: api.enterpriseproducts.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Enterprise Products Partners Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Enterprise Products Partners, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Enterprise Products Partners
provider_slug: enterprise-products-partners
slug: enterprise-products-partners-domain-security
source_filename: enterprise-products-partners-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.enterpriseproducts.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: false\n- host: api.enterpriseproducts.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: enterpriseproducts.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/enterprise-products-partners/security/enterprise-products-partners-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Energy
- Midstream
- Natural Gas
- Pipelines
- Fortune 100
- Oil and Gas
---
