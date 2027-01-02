---
api_specs:
- filename: applied-industrial-technologies-orders-api-openapi.yml
  format: yaml
  label: Applied Industrial Technologies Orders API
  slug: applied-industrial-technologies-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applied-industrial-technologies/openapi/applied-industrial-technologies-orders-api-openapi.yml
- filename: applied-industrial-technologies-products-api-openapi.yml
  format: yaml
  label: Applied Industrial Technologies Products API
  slug: applied-industrial-technologies-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applied-industrial-technologies/openapi/applied-industrial-technologies-products-api-openapi.yml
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
  domain: applied.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: applied-industrial-technologies.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: www.applied.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.applied-industrial-technologies.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Applied Industrial Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Applied Industrial Technologies, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Applied Industrial Technologies
provider_slug: applied-industrial-technologies
slug: applied-industrial-technologies-domain-security
source_filename: applied-industrial-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.applied.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: null\n- host: api.applied-industrial-technologies.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: applied.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: applied-industrial-technologies.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/applied-industrial-technologies/security/applied-industrial-technologies-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Industrial Distribution
- Bearings
- Power Transmission
- Fluid Power
- Supply Chain
- Fortune 1000
---
