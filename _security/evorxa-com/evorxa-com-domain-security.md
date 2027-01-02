---
api_specs:
- filename: evorxa-com-ai-agent-api-openapi.yml
  format: yaml
  label: Evorxa AI Agent API
  slug: evorxa-com-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-ai-agent-api-openapi.yml
- filename: evorxa-com-announcements-api-openapi.yml
  format: yaml
  label: Evorxa Announcements API
  slug: evorxa-com-announcements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-announcements-api-openapi.yml
- filename: evorxa-com-authentication-api-openapi.yml
  format: yaml
  label: Evorxa Authentication API
  slug: evorxa-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-authentication-api-openapi.yml
- filename: evorxa-com-catalog-api-openapi.yml
  format: yaml
  label: Evorxa Catalog API
  slug: evorxa-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-catalog-api-openapi.yml
- filename: evorxa-com-ddos-protection-api-openapi.yml
  format: yaml
  label: Evorxa DDoS Protection API
  slug: evorxa-com-ddos-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-ddos-protection-api-openapi.yml
- filename: evorxa-com-instances-api-openapi.yml
  format: yaml
  label: Evorxa Instances API
  slug: evorxa-com-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-instances-api-openapi.yml
- filename: evorxa-com-shield-firewall-visibility-api-openapi.yml
  format: yaml
  label: Evorxa Shield · Firewall & Visibility API
  slug: evorxa-com-shield-firewall-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-shield-firewall-visibility-api-openapi.yml
- filename: evorxa-com-ssh-keys-api-openapi.yml
  format: yaml
  label: Evorxa SSH Keys API
  slug: evorxa-com-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-ssh-keys-api-openapi.yml
- filename: evorxa-com-team-api-openapi.yml
  format: yaml
  label: Evorxa Team API
  slug: evorxa-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-team-api-openapi.yml
- filename: evorxa-com-wallet-billing-api-openapi.yml
  format: yaml
  label: Evorxa Wallet & Billing API
  slug: evorxa-com-wallet-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-wallet-billing-api-openapi.yml
- filename: evorxa-com-web-application-firewall-api-openapi.yml
  format: yaml
  label: Evorxa Web Application Firewall API
  slug: evorxa-com-web-application-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evorxa-com/openapi/evorxa-com-web-application-firewall-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-28'
    index:
    - alpn:
      - h2
      - h3
      target: evorxa.com
    published: true
  dnssec: true
  dnssec_validated: false
  domain: evorxa.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
hosts:
- cert_expires: Jan 28 17:13:28 2027 GMT
  host: evorxa.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Evorxa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Evorxa, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Evorxa
provider_slug: evorxa-com
slug: evorxa-com-domain-security
source_filename: evorxa-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: evorxa.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 17:13:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: evorxa.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - facebook\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-28'\n    published: true\n    index:\n    - target: evorxa.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/evorxa-com/security/evorxa-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- VPS
- Hosting
- Game Servers
- DDoS Protection
- AI Agent
- Reseller
- Cloud Compute
---
