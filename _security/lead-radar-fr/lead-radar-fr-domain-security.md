---
api_specs:
- filename: lead-radar-fr-auth-api-openapi.yml
  format: yaml
  label: Lead Radar Auth API
  slug: lead-radar-fr-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lead-radar-fr/openapi/lead-radar-fr-auth-api-openapi.yml
- filename: lead-radar-fr-credits-api-openapi.yml
  format: yaml
  label: Lead Radar Credits API
  slug: lead-radar-fr-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lead-radar-fr/openapi/lead-radar-fr-credits-api-openapi.yml
- filename: lead-radar-fr-keys-api-openapi.yml
  format: yaml
  label: Lead Radar Keys API
  slug: lead-radar-fr-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lead-radar-fr/openapi/lead-radar-fr-keys-api-openapi.yml
- filename: lead-radar-fr-leads-api-openapi.yml
  format: yaml
  label: Lead Radar Leads API
  slug: lead-radar-fr-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lead-radar-fr/openapi/lead-radar-fr-leads-api-openapi.yml
- filename: lead-radar-fr-searches-api-openapi.yml
  format: yaml
  label: Lead Radar Searches API
  slug: lead-radar-fr-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lead-radar-fr/openapi/lead-radar-fr-searches-api-openapi.yml
- filename: lead-radar-fr-stripe-api-openapi.yml
  format: yaml
  label: Lead Radar Stripe API
  slug: lead-radar-fr-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lead-radar-fr/openapi/lead-radar-fr-stripe-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: lead-radar.fr
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 08:52:59 2027 GMT
  host: lead-radar.fr
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lead Radar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lead Radar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Lead Radar
provider_slug: lead-radar-fr
slug: lead-radar-fr-domain-security
source_filename: lead-radar-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lead-radar.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 08:52:59 2027 GMT\n  hsts: false\ndomains:\n- domain: lead-radar.fr\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lead-radar-fr/security/lead-radar-fr-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- B2B
- Lead Generation
- French Market
- Software-as-a-Service
- Prospecting
---
