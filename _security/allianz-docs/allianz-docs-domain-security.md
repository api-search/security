---
api_specs:
- filename: allianz-docs-certificates-api-openapi.yml
  format: yaml
  label: Allianz Certificates API
  slug: allianz-docs-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allianz-docs/openapi/allianz-docs-certificates-api-openapi.yml
- filename: allianz-docs-leads-api-openapi.yml
  format: yaml
  label: Allianz Leads API
  slug: allianz-docs-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allianz-docs/openapi/allianz-docs-leads-api-openapi.yml
- filename: allianz-docs-policy-details-api-openapi.yml
  format: yaml
  label: Allianz Policy Details API
  slug: allianz-docs-policy-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allianz-docs/openapi/allianz-docs-policy-details-api-openapi.yml
- filename: allianz-docs-price-estimates-api-openapi.yml
  format: yaml
  label: Allianz Price Estimates API
  slug: allianz-docs-price-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allianz-docs/openapi/allianz-docs-price-estimates-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: allianz.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - google
  - webex
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: allianz-assistance.ca
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - cisco
  - google
  - microsoft
  - webex
hosts:
- cert_expires: Feb  6 09:37:49 2027 GMT
  host: www.allianz.com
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
- cert_expires: Mar 15 02:10:41 2027 GMT
  host: developer.allianz-assistance.ca
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 01:20:21 2027 GMT
  host: api.allianz-assistance.ca
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Allianz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Allianz, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Allianz
provider_slug: allianz-docs
slug: allianz-docs-domain-security
source_filename: allianz-docs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.allianz.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 09:37:49 2027 GMT\n  hsts: null\n- host: developer.allianz-assistance.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 02:10:41 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: api.allianz-assistance.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 01:20:21 2027 GMT\n  hsts: null\ndomains:\n- domain: allianz.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - google\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: allianz-assistance.ca\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - cisco\n  - google\n  - microsoft\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/allianz-docs/security/allianz-docs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Services
- Insurance
- Asset Management
---
