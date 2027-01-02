---
api_specs:
- filename: flows360-purchase-orders-api-openapi.yml
  format: yaml
  label: Flows360 Purchase Orders API
  slug: flows360-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flows360/openapi/flows360-purchase-orders-api-openapi.yml
- filename: flows360-session-api-openapi.yml
  format: yaml
  label: Flows360 Session API
  slug: flows360-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flows360/openapi/flows360-session-api-openapi.yml
- filename: flows360-suppliers-api-openapi.yml
  format: yaml
  label: Flows360 Suppliers API
  slug: flows360-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flows360/openapi/flows360-suppliers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flows360.co
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: your-metabase-instance.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 13:43:26 2027 GMT
  host: www.flows360.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: your-metabase-instance.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Flows360 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flows360, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Flows360
provider_slug: flows360
slug: flows360-domain-security
source_filename: flows360-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flows360.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 13:43:26 2027 GMT\n  hsts: false\n- host: your-metabase-instance.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: flows360.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: your-metabase-instance.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flows360/security/flows360-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Automation
- Workflows
- Integration
- Software-as-a-Service
---
