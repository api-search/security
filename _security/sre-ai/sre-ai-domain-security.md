---
api_specs:
- filename: sre-ai-openapi-generated.yml
  format: yaml
  label: SRE.ai API
  slug: sre-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sre-ai/openapi/_ae-authored/sre-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sre.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb 12 06:04:35 2027 GMT
  host: sre.ai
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
name: SRE.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SRE.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SRE.ai
provider_slug: sre-ai
slug: sre-ai-domain-security
source_filename: sre-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sre.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:04:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sre.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sre-ai/security/sre-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- DevOps
- Salesforce
- AI Agents
- Deployment Automation
- Release Management
- Enterprise Software
---
