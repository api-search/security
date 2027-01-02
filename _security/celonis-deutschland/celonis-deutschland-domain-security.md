---
api_specs:
- filename: celonis-deutschland-openapi-generated.yml
  format: yaml
  label: Celonis Deutschland API
  slug: celonis-deutschland-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celonis-deutschland/openapi/_ae-authored/celonis-deutschland-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "godaddy.com"
  - 0 issue "digicert.com"
  - 0 issue "amazon.com"
  - 0 issue "certainly.com"
  - 0 iodef "mailto:internalsupport@celonis.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: celonis.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Jan 30 03:15:51 2027 GMT
  host: developer.celonis.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Celonis Deutschland Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Celonis Deutschland, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Celonis Deutschland
provider_slug: celonis-deutschland
slug: celonis-deutschland-domain-security
source_filename: celonis-deutschland-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.celonis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 03:15:51 2027 GMT\n  hsts: false\ndomains:\n- domain: celonis.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"certainly.com\"\n  - 0 iodef \"mailto:internalsupport@celonis.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/celonis-deutschland/security/celonis-deutschland-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Process Mining
- Data Integration
- Artificial Intelligence
---
