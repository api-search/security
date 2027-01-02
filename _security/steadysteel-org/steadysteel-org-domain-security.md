---
api_specs:
- filename: steadysteel-org-catalog-api-openapi.yml
  format: yaml
  label: Steady Steel Catalog API
  slug: steadysteel-org-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadysteel-org/openapi/steadysteel-org-catalog-api-openapi.yml
- filename: steadysteel-org-handoffs-api-openapi.yml
  format: yaml
  label: Steady Steel Handoffs API
  slug: steadysteel-org-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadysteel-org/openapi/steadysteel-org-handoffs-api-openapi.yml
- filename: steadysteel-org-meta-api-openapi.yml
  format: yaml
  label: Steady Steel Meta API
  slug: steadysteel-org-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadysteel-org/openapi/steadysteel-org-meta-api-openapi.yml
- filename: steadysteel-org-quotes-api-openapi.yml
  format: yaml
  label: Steady Steel Quotes API
  slug: steadysteel-org-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadysteel-org/openapi/steadysteel-org-quotes-api-openapi.yml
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
  domain: steadysteel.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 14 01:28:37 2027 GMT
  host: www.steadysteel.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Steady Steel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Steady Steel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Steady Steel
provider_slug: steadysteel-org
slug: steadysteel-org-domain-security
source_filename: steadysteel-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.steadysteel.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 01:28:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: steadysteel.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/steadysteel-org/security/steadysteel-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Steel
- Fabrication
- Manufacturing
- Newmarket
- Ontario
---
