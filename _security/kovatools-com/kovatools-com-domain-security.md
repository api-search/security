---
api_specs:
- filename: kovatools-com-authentication-api-openapi.yml
  format: yaml
  label: Kova Authentication API
  slug: kovatools-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovatools-com/openapi/kovatools-com-authentication-api-openapi.yml
- filename: kovatools-com-briefs-api-openapi.yml
  format: yaml
  label: Kova Briefs API
  slug: kovatools-com-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovatools-com/openapi/kovatools-com-briefs-api-openapi.yml
- filename: kovatools-com-journal-api-openapi.yml
  format: yaml
  label: Kova Journal API
  slug: kovatools-com-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovatools-com/openapi/kovatools-com-journal-api-openapi.yml
- filename: kovatools-com-portfolio-api-openapi.yml
  format: yaml
  label: Kova Portfolio API
  slug: kovatools-com-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovatools-com/openapi/kovatools-com-portfolio-api-openapi.yml
- filename: kovatools-com-simulations-api-openapi.yml
  format: yaml
  label: Kova Simulations API
  slug: kovatools-com-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovatools-com/openapi/kovatools-com-simulations-api-openapi.yml
- filename: kovatools-com-strategies-api-openapi.yml
  format: yaml
  label: Kova Strategies API
  slug: kovatools-com-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovatools-com/openapi/kovatools-com-strategies-api-openapi.yml
- filename: kovatools-com-strategy-intelligence-api-openapi.yml
  format: yaml
  label: Kova Strategy Intelligence API
  slug: kovatools-com-strategy-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovatools-com/openapi/kovatools-com-strategy-intelligence-api-openapi.yml
- filename: kovatools-com-versions-api-openapi.yml
  format: yaml
  label: Kova Versions API
  slug: kovatools-com-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovatools-com/openapi/kovatools-com-versions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kovatools.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 01:56:28 2027 GMT
  host: kovatools.com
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
name: Kova Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kova, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Kova
provider_slug: kovatools-com
slug: kovatools-com-domain-security
source_filename: kovatools-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kovatools.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 01:56:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kovatools.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kovatools-com/security/kovatools-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Finance
- Investment
- Portfolio
- Alignment
- Software-as-a-Service
- Artificial Intelligence
---
