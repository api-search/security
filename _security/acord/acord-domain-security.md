---
api_specs:
- filename: acord-claims-api-openapi.yml
  format: yaml
  label: ACORD Claims API
  slug: acord-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acord/openapi/acord-claims-api-openapi.yml
- filename: acord-party-api-openapi.yml
  format: yaml
  label: ACORD Party API
  slug: acord-party-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acord/openapi/acord-party-api-openapi.yml
- filename: acord-policy-api-openapi.yml
  format: yaml
  label: ACORD Policy API
  slug: acord-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acord/openapi/acord-policy-api-openapi.yml
- filename: acord-underwriting-api-openapi.yml
  format: yaml
  label: ACORD Underwriting API
  slug: acord-underwriting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acord/openapi/acord-underwriting-api-openapi.yml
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
  domain: acord.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Jun 12 23:59:59 2027 GMT
  host: www.acord.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ACORD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ACORD, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ACORD
provider_slug: acord
slug: acord-domain-security
source_filename: acord-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.acord.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: acord.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acord/security/acord-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Claims
- Data Standards
- Insurance
- Policy
- Property and Casualty
- Reinsurance
- Standards
- Underwriting
- XML
---
