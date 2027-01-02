---
api_specs:
- filename: stellar-cyber-alerts-api-openapi.yml
  format: yaml
  label: Stellar Cyber Alerts API
  slug: stellar-cyber-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellar-cyber/openapi/stellar-cyber-alerts-api-openapi.yml
- filename: stellar-cyber-authentication-api-openapi.yml
  format: yaml
  label: Stellar Cyber Authentication API
  slug: stellar-cyber-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellar-cyber/openapi/stellar-cyber-authentication-api-openapi.yml
- filename: stellar-cyber-cases-api-openapi.yml
  format: yaml
  label: Stellar Cyber Cases API
  slug: stellar-cyber-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellar-cyber/openapi/stellar-cyber-cases-api-openapi.yml
- filename: stellar-cyber-connectors-api-openapi.yml
  format: yaml
  label: Stellar Cyber Connectors API
  slug: stellar-cyber-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellar-cyber/openapi/stellar-cyber-connectors-api-openapi.yml
- filename: stellar-cyber-events-api-openapi.yml
  format: yaml
  label: Stellar Cyber Events API
  slug: stellar-cyber-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellar-cyber/openapi/stellar-cyber-events-api-openapi.yml
- filename: stellar-cyber-playbooks-api-openapi.yml
  format: yaml
  label: Stellar Cyber Playbooks API
  slug: stellar-cyber-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellar-cyber/openapi/stellar-cyber-playbooks-api-openapi.yml
- filename: stellar-cyber-queries-api-openapi.yml
  format: yaml
  label: Stellar Cyber Queries API
  slug: stellar-cyber-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellar-cyber/openapi/stellar-cyber-queries-api-openapi.yml
- filename: stellar-cyber-reports-api-openapi.yml
  format: yaml
  label: Stellar Cyber Reports API
  slug: stellar-cyber-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellar-cyber/openapi/stellar-cyber-reports-api-openapi.yml
- filename: stellar-cyber-sensors-api-openapi.yml
  format: yaml
  label: Stellar Cyber Sensors API
  slug: stellar-cyber-sensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellar-cyber/openapi/stellar-cyber-sensors-api-openapi.yml
- filename: stellar-cyber-tenants-api-openapi.yml
  format: yaml
  label: Stellar Cyber Tenants API
  slug: stellar-cyber-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellar-cyber/openapi/stellar-cyber-tenants-api-openapi.yml
- filename: stellar-cyber-watchlists-api-openapi.yml
  format: yaml
  label: Stellar Cyber Watchlists API
  slug: stellar-cyber-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellar-cyber/openapi/stellar-cyber-watchlists-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "godaddy.com"
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stellarcyber.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: May 27 00:34:07 2027 GMT
  host: stellarcyber.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 00:34:07 2027 GMT
  host: docs.stellarcyber.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Stellar Cyber Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stellar Cyber, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Stellar Cyber
provider_slug: stellar-cyber
slug: stellar-cyber-domain-security
source_filename: stellar-cyber-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stellarcyber.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 00:34:07 2027 GMT\n  hsts: false\n- host: docs.stellarcyber.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 00:34:07 2027 GMT\n  hsts: null\ndomains:\n- domain: stellarcyber.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/stellar-cyber/security/stellar-cyber-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cybersecurity
- Security
- XDR
- SIEM
- SOAR
- Artificial Intelligence
---
