---
api_specs:
- filename: theprofound-agency-catalog-api-openapi.yml
  format: yaml
  label: The Profound Agency Catalog API
  slug: theprofound-agency-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theprofound-agency/openapi/theprofound-agency-catalog-api-openapi.yml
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
  domain: theprofound.agency
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 31 03:51:57 2027 GMT
  host: theprofound.agency
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Profound Agency Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Profound Agency, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: The Profound Agency
provider_slug: theprofound-agency
slug: theprofound-agency-domain-security
source_filename: theprofound-agency-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: theprofound.agency\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 03:51:57 2027 GMT\n  hsts: false\ndomains:\n- domain: theprofound.agency\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theprofound-agency/security/theprofound-agency-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Marketing
- Artificial Intelligence
- Media
- SEO
- Geo
---
