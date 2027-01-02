---
api_specs:
- filename: peppyrus-message-api-openapi.yml
  format: yaml
  label: Peppyrus Message API
  slug: peppyrus-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppyrus/openapi/peppyrus-message-api-openapi.yml
- filename: peppyrus-organization-api-openapi.yml
  format: yaml
  label: Peppyrus Organization API
  slug: peppyrus-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppyrus/openapi/peppyrus-organization-api-openapi.yml
- filename: peppyrus-peppol-api-openapi.yml
  format: yaml
  label: Peppyrus Peppol API
  slug: peppyrus-peppol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppyrus/openapi/peppyrus-peppol-api-openapi.yml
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
  domain: peppyrus.be
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  3 20:04:47 2027 GMT
  host: peppyrus.be
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 01:07:34 2027 GMT
  host: api.peppyrus.be
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Peppyrus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Peppyrus, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Peppyrus
provider_slug: peppyrus
slug: peppyrus-domain-security
source_filename: peppyrus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peppyrus.be\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 20:04:47 2027 GMT\n  hsts: null\n- host: api.peppyrus.be\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 01:07:34 2027 GMT\n  hsts: null\ndomains:\n- domain: peppyrus.be\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peppyrus/security/peppyrus-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Peppol
- E-Invoicing
- Free
---
