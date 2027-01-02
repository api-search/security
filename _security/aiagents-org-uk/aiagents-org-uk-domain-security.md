---
api_specs:
- filename: aiagents-org-uk-openapi-generated.yml
  format: yaml
  label: UK AI Facts Feed (AI Agents UK) API
  slug: aiagents-org-uk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagents-org-uk/openapi/_ae-authored/aiagents-org-uk-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 issue "pki.goog"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "pki.goog"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aiagents.org.uk
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 07:08:22 2027 GMT
  host: aiagents.org.uk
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
name: UK AI Facts Feed (AI Agents UK) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UK AI Facts Feed (AI Agents UK), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: UK AI Facts Feed (AI Agents UK)
provider_slug: aiagents-org-uk
slug: aiagents-org-uk-domain-security
source_filename: aiagents-org-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aiagents.org.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 07:08:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aiagents.org.uk\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aiagents-org-uk/security/aiagents-org-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- United Kingdom
- Data
- Pricing
- Subscription
---
