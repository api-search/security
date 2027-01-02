---
api_specs:
- filename: zabbix-actions-api-openapi.yml
  format: yaml
  label: Zabbix Actions API
  slug: zabbix-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zabbix/openapi/zabbix-actions-api-openapi.yml
- filename: zabbix-authentication-api-openapi.yml
  format: yaml
  label: Zabbix Authentication API
  slug: zabbix-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zabbix/openapi/zabbix-authentication-api-openapi.yml
- filename: zabbix-events-api-openapi.yml
  format: yaml
  label: Zabbix Events API
  slug: zabbix-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zabbix/openapi/zabbix-events-api-openapi.yml
- filename: zabbix-history-api-openapi.yml
  format: yaml
  label: Zabbix History API
  slug: zabbix-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zabbix/openapi/zabbix-history-api-openapi.yml
- filename: zabbix-host-groups-api-openapi.yml
  format: yaml
  label: Zabbix Host Groups API
  slug: zabbix-host-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zabbix/openapi/zabbix-host-groups-api-openapi.yml
- filename: zabbix-hosts-api-openapi.yml
  format: yaml
  label: Zabbix Hosts API
  slug: zabbix-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zabbix/openapi/zabbix-hosts-api-openapi.yml
- filename: zabbix-items-api-openapi.yml
  format: yaml
  label: Zabbix Items API
  slug: zabbix-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zabbix/openapi/zabbix-items-api-openapi.yml
- filename: zabbix-problems-api-openapi.yml
  format: yaml
  label: Zabbix Problems API
  slug: zabbix-problems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zabbix/openapi/zabbix-problems-api-openapi.yml
- filename: zabbix-triggers-api-openapi.yml
  format: yaml
  label: Zabbix Triggers API
  slug: zabbix-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zabbix/openapi/zabbix-triggers-api-openapi.yml
- filename: zabbix-users-api-openapi.yml
  format: yaml
  label: Zabbix Users API
  slug: zabbix-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zabbix/openapi/zabbix-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zabbix.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jan 31 21:32:22 2027 GMT
  host: www.zabbix.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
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
name: Zabbix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zabbix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zabbix
provider_slug: zabbix
slug: zabbix-domain-security
source_filename: zabbix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zabbix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 21:32:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zabbix.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zabbix/security/zabbix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Monitoring
- Infrastructure
- Networks
- Alerting
- Open Source
- Observability
---
