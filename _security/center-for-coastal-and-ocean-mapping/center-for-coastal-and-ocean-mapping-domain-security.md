---
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unh.edu
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jun  5 14:49:15 2027 GMT
  host: ccom.unh.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Center for Coastal and Ocean Mapping Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Center for Coastal and Ocean Mapping, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Center for Coastal and Ocean Mapping
provider_slug: center-for-coastal-and-ocean-mapping
slug: center-for-coastal-and-ocean-mapping-domain-security
source_filename: center-for-coastal-and-ocean-mapping-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ccom.unh.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 14:49:15 2027 GMT\n  hsts: false\ndomains:\n- domain: unh.edu\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/center-for-coastal-and-ocean-mapping/security/center-for-coastal-and-ocean-mapping-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Research
- Ocean Mapping
- Geospatial
- Open Data
---
