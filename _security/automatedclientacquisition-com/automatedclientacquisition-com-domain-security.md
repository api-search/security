---
api_specs:
- filename: automatedclientacquisition-com-openapi-generated.yml
  format: yaml
  label: Automated Client Acquisition API
  slug: automatedclientacquisition-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automatedclientacquisition-com/openapi/_ae-authored/automatedclientacquisition-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: automatedclientacquisition.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan  9 12:59:18 2027 GMT
  host: www.automatedclientacquisition.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 19:07:58 2027 GMT
  host: api.automatedclientacquisition.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Automated Client Acquisition Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Automated Client Acquisition, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Automated Client Acquisition
provider_slug: automatedclientacquisition-com
slug: automatedclientacquisition-com-domain-security
source_filename: automatedclientacquisition-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.automatedclientacquisition.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 12:59:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.automatedclientacquisition.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 19:07:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: automatedclientacquisition.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/automatedclientacquisition-com/security/automatedclientacquisition-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cold Email
- LinkedIn Outreach
- Lead Generation
- Marketing Automation
- Content farming
- Email Infrastructure
- AI Agents
---
