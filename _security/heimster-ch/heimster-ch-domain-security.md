---
api_specs:
- filename: heimster-ch-analytics-api-openapi.yml
  format: yaml
  label: Heimster Analytics API
  slug: heimster-ch-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-analytics-api-openapi.yml
- filename: heimster-ch-anlageobjekte-api-openapi.yml
  format: yaml
  label: Heimster Anlageobjekte API
  slug: heimster-ch-anlageobjekte-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-anlageobjekte-api-openapi.yml
- filename: heimster-ch-applications-api-openapi.yml
  format: yaml
  label: Heimster Applications API
  slug: heimster-ch-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-applications-api-openapi.yml
- filename: heimster-ch-contacts-api-openapi.yml
  format: yaml
  label: Heimster Contacts API
  slug: heimster-ch-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-contacts-api-openapi.yml
- filename: heimster-ch-email-api-openapi.yml
  format: yaml
  label: Heimster Email API
  slug: heimster-ch-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-email-api-openapi.yml
- filename: heimster-ch-export-api-openapi.yml
  format: yaml
  label: Heimster Export API
  slug: heimster-ch-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-export-api-openapi.yml
- filename: heimster-ch-follow-ups-api-openapi.yml
  format: yaml
  label: Heimster Follow Ups API
  slug: heimster-ch-follow-ups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-follow-ups-api-openapi.yml
- filename: heimster-ch-interested-parties-api-openapi.yml
  format: yaml
  label: Heimster Interested Parties API
  slug: heimster-ch-interested-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-interested-parties-api-openapi.yml
- filename: heimster-ch-leads-api-openapi.yml
  format: yaml
  label: Heimster Leads API
  slug: heimster-ch-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-leads-api-openapi.yml
- filename: heimster-ch-listings-api-openapi.yml
  format: yaml
  label: Heimster Listings API
  slug: heimster-ch-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-listings-api-openapi.yml
- filename: heimster-ch-objects-api-openapi.yml
  format: yaml
  label: Heimster Objects API
  slug: heimster-ch-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-objects-api-openapi.yml
- filename: heimster-ch-opportunities-api-openapi.yml
  format: yaml
  label: Heimster Opportunities API
  slug: heimster-ch-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-opportunities-api-openapi.yml
- filename: heimster-ch-projects-api-openapi.yml
  format: yaml
  label: Heimster Projects API
  slug: heimster-ch-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-projects-api-openapi.yml
- filename: heimster-ch-tasks-api-openapi.yml
  format: yaml
  label: Heimster Tasks API
  slug: heimster-ch-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-tasks-api-openapi.yml
- filename: heimster-ch-telephony-api-openapi.yml
  format: yaml
  label: Heimster Telephony API
  slug: heimster-ch-telephony-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-telephony-api-openapi.yml
- filename: heimster-ch-viewings-api-openapi.yml
  format: yaml
  label: Heimster Viewings API
  slug: heimster-ch-viewings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimster-ch/openapi/heimster-ch-viewings-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:dmarc@heimster.ch"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: heimster.ch
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 13:00:55 2027 GMT
  host: heimster.ch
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
name: Heimster Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Heimster, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Heimster
provider_slug: heimster-ch
slug: heimster-ch-domain-security
source_filename: heimster-ch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heimster.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 13:00:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: heimster.ch\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:dmarc@heimster.ch\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heimster-ch/security/heimster-ch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Software
- CRM
- Artificial Intelligence
- Swiss
---
