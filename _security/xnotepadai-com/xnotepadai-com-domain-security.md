---
api_specs:
- filename: xnotepadai-com-openapi-generated.yml
  format: yaml
  label: xNotePadAI API
  slug: xnotepadai-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xnotepadai-com/openapi/_ae-authored/xnotepadai-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "0 issue \"comodoca.com\""
  - 0 issue "0 issue \"digicert.com\""
  - 0 issue "0 issue \"letsencrypt.org\""
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: xnotepadai.com
  spf: true
hosts:
- cert_expires: Jan 16 20:31:52 2027 GMT
  host: xnotepadai.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: xNotePadAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xNotePadAI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: xNotePadAI
provider_slug: xnotepadai-com
slug: xnotepadai-com-domain-security
source_filename: xnotepadai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xnotepadai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 20:31:52 2027 GMT\n  hsts: false\ndomains:\n- domain: xnotepadai.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"0 issue \\\"comodoca.com\\\"\"\n  - 0 issue \"0 issue \\\"digicert.com\\\"\"\n  - 0 issue \"0 issue \\\"letsencrypt.org\\\"\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xnotepadai-com/security/xnotepadai-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Notepad
- Artificial Intelligence
- Privacy
- Free
- Productivity
---
