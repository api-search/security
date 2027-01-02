---
api_specs:
- filename: soiloptix-analyses-billable-api-openapi.yml
  format: yaml
  label: SoilOptix Analyses - Billable API
  slug: soiloptix-analyses-billable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soiloptix/openapi/soiloptix-analyses-billable-api-openapi.yml
- filename: soiloptix-analyses-read-api-openapi.yml
  format: yaml
  label: SoilOptix Analyses - Read API
  slug: soiloptix-analyses-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soiloptix/openapi/soiloptix-analyses-read-api-openapi.yml
- filename: soiloptix-authentication-api-openapi.yml
  format: yaml
  label: SoilOptix Authentication API
  slug: soiloptix-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soiloptix/openapi/soiloptix-authentication-api-openapi.yml
- filename: soiloptix-businesses-api-openapi.yml
  format: yaml
  label: SoilOptix Businesses API
  slug: soiloptix-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soiloptix/openapi/soiloptix-businesses-api-openapi.yml
- filename: soiloptix-countries-api-openapi.yml
  format: yaml
  label: SoilOptix Countries API
  slug: soiloptix-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soiloptix/openapi/soiloptix-countries-api-openapi.yml
- filename: soiloptix-farms-api-openapi.yml
  format: yaml
  label: SoilOptix Farms API
  slug: soiloptix-farms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soiloptix/openapi/soiloptix-farms-api-openapi.yml
- filename: soiloptix-fields-api-openapi.yml
  format: yaml
  label: SoilOptix Fields API
  slug: soiloptix-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soiloptix/openapi/soiloptix-fields-api-openapi.yml
- filename: soiloptix-my-account-api-openapi.yml
  format: yaml
  label: SoilOptix My Account API
  slug: soiloptix-my-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soiloptix/openapi/soiloptix-my-account-api-openapi.yml
- filename: soiloptix-v3-boundaries-api-openapi.yml
  format: yaml
  label: SoilOptix v3 - Boundaries API
  slug: soiloptix-v3-boundaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soiloptix/openapi/soiloptix-v3-boundaries-api-openapi.yml
- filename: soiloptix-v3-customers-api-openapi.yml
  format: yaml
  label: SoilOptix v3 - Customers API
  slug: soiloptix-v3-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soiloptix/openapi/soiloptix-v3-customers-api-openapi.yml
- filename: soiloptix-v3-farms-api-openapi.yml
  format: yaml
  label: SoilOptix v3 - Farms API
  slug: soiloptix-v3-farms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soiloptix/openapi/soiloptix-v3-farms-api-openapi.yml
- filename: soiloptix-v3-fields-api-openapi.yml
  format: yaml
  label: SoilOptix v3 - Fields API
  slug: soiloptix-v3-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soiloptix/openapi/soiloptix-v3-fields-api-openapi.yml
- filename: soiloptix-v3-identity-api-openapi.yml
  format: yaml
  label: SoilOptix v3 - Identity API
  slug: soiloptix-v3-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soiloptix/openapi/soiloptix-v3-identity-api-openapi.yml
- filename: soiloptix-v3-sets-api-openapi.yml
  format: yaml
  label: SoilOptix v3 - Sets API
  slug: soiloptix-v3-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soiloptix/openapi/soiloptix-v3-sets-api-openapi.yml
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
  domain: soiloptix.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 13:11:16 2027 GMT
  host: soiloptix.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 13:11:16 2027 GMT
  host: api.soiloptix.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SoilOptix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SoilOptix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SoilOptix
provider_slug: soiloptix
slug: soiloptix-domain-security
source_filename: soiloptix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: soiloptix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 13:11:16 2027 GMT\n  hsts: false\n- host: api.soiloptix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 13:11:16 2027 GMT\n  hsts: false\ndomains:\n- domain: soiloptix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soiloptix/security/soiloptix-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agriculture
- Soil-Analysis
- Precision Agriculture
- Mapping
- Technology
---
