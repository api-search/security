---
api_specs:
- filename: brocade-chassis-api-openapi.yml
  format: yaml
  label: Brocade Chassis API
  slug: brocade-chassis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brocade/openapi/brocade-chassis-api-openapi.yml
- filename: brocade-interfaces-api-openapi.yml
  format: yaml
  label: Brocade Interfaces API
  slug: brocade-interfaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brocade/openapi/brocade-interfaces-api-openapi.yml
- filename: brocade-operations-api-openapi.yml
  format: yaml
  label: Brocade Operations API
  slug: brocade-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brocade/openapi/brocade-operations-api-openapi.yml
- filename: brocade-session-api-openapi.yml
  format: yaml
  label: Brocade Session API
  slug: brocade-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brocade/openapi/brocade-session-api-openapi.yml
- filename: brocade-switch-api-openapi.yml
  format: yaml
  label: Brocade Switch API
  slug: brocade-switch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brocade/openapi/brocade-switch-api-openapi.yml
- filename: brocade-zoning-api-openapi.yml
  format: yaml
  label: Brocade Zoning API
  slug: brocade-zoning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brocade/openapi/brocade-zoning-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: broadcom.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: techdocs.broadcom.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: www.broadcom.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: docs.broadcom.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Brocade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brocade, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Brocade
provider_slug: brocade
slug: brocade-domain-security
source_filename: brocade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: techdocs.broadcom.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.broadcom.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.broadcom.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: broadcom.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brocade/security/brocade-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data Center
- Directors
- Fibre Channel
- Network Automation
- Networking
- SAN
- Storage Area Networks
- Switches
- Fortune 1000
---
