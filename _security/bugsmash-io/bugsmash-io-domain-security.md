---
api_specs:
- filename: bugsmash-io-comments-openapi-generated.yml
  format: yaml
  label: BugSmash comments API
  slug: comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsmash-io/openapi/_ae-authored/bugsmash-io-comments-openapi-generated.yml
- filename: bugsmash-io-folders-openapi-generated.yml
  format: yaml
  label: BugSmash folders API
  slug: folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsmash-io/openapi/_ae-authored/bugsmash-io-folders-openapi-generated.yml
- filename: bugsmash-io-projects-openapi-generated.yml
  format: yaml
  label: BugSmash projects API
  slug: projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsmash-io/openapi/_ae-authored/bugsmash-io-projects-openapi-generated.yml
- filename: bugsmash-io-versions-openapi-generated.yml
  format: yaml
  label: BugSmash versions API
  slug: versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsmash-io/openapi/_ae-authored/bugsmash-io-versions-openapi-generated.yml
- filename: bugsmash-io-webhooks-openapi-generated.yml
  format: yaml
  label: BugSmash webhooks API
  slug: webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsmash-io/openapi/_ae-authored/bugsmash-io-webhooks-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: bugsmash.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 09:04:48 2027 GMT
  host: bugsmash.io
  hsts: false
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
name: BugSmash Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BugSmash, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: BugSmash
provider_slug: bugsmash-io
slug: bugsmash-io-domain-security
source_filename: bugsmash-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bugsmash.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 09:04:48 2027 GMT\n  hsts: false\ndomains:\n- domain: bugsmash.io\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bugsmash-io/security/bugsmash-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Visual Feedback
- Design Review
- Annotation
- Collaboration
- Bug Tracking
- Webhook
- MCP
- Proofing
---
