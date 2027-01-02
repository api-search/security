---
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@perplexity.ai"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: perplexity.ai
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
  - google
  - hubspot
  - microsoft
  - notion
  - openai
  - slack
  - stripe
  - zoom
hosts:
- cert_expires: Mar 11 14:08:59 2027 GMT
  host: www.perplexity.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Comet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Comet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Comet
provider_slug: comet-browser
slug: comet-browser-domain-security
source_filename: comet-browser-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.perplexity.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 14:08:59 2027 GMT\n  hsts: null\ndomains:\n- domain: perplexity.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@perplexity.ai\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n \
  \   checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/comet-browser/security/comet-browser-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Browser
- Consumer
- Agents
- Chromium
- Search
- Perplexity
---
