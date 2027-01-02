---
api_specs:
- filename: cybelangel-adm-inventory-api-openapi.yml
  format: yaml
  label: CybelAngel ADM Inventory API
  slug: cybelangel-adm-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybelangel/openapi/cybelangel-adm-inventory-api-openapi.yml
- filename: cybelangel-alerts-api-openapi.yml
  format: yaml
  label: CybelAngel Alerts API
  slug: cybelangel-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybelangel/openapi/cybelangel-alerts-api-openapi.yml
- filename: cybelangel-asset-api-openapi.yml
  format: yaml
  label: CybelAngel Asset API
  slug: cybelangel-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybelangel/openapi/cybelangel-asset-api-openapi.yml
- filename: cybelangel-audit-logs-api-openapi.yml
  format: yaml
  label: CybelAngel audit logs API
  slug: cybelangel-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybelangel/openapi/cybelangel-audit-logs-api-openapi.yml
- filename: cybelangel-credential-watchlist-api-openapi.yml
  format: yaml
  label: CybelAngel Credential watchlist API
  slug: cybelangel-credential-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybelangel/openapi/cybelangel-credential-watchlist-api-openapi.yml
- filename: cybelangel-domain-watchlist-api-openapi.yml
  format: yaml
  label: CybelAngel Domain watchlist API
  slug: cybelangel-domain-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybelangel/openapi/cybelangel-domain-watchlist-api-openapi.yml
- filename: cybelangel-incident-reports-api-openapi.yml
  format: yaml
  label: CybelAngel Incident reports API
  slug: cybelangel-incident-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybelangel/openapi/cybelangel-incident-reports-api-openapi.yml
- filename: cybelangel-keywords-api-openapi.yml
  format: yaml
  label: CybelAngel Keywords API
  slug: cybelangel-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybelangel/openapi/cybelangel-keywords-api-openapi.yml
- filename: cybelangel-reports-api-openapi.yml
  format: yaml
  label: CybelAngel Reports API
  slug: cybelangel-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybelangel/openapi/cybelangel-reports-api-openapi.yml
- filename: cybelangel-stats-api-openapi.yml
  format: yaml
  label: CybelAngel Stats API
  slug: cybelangel-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybelangel/openapi/cybelangel-stats-api-openapi.yml
- filename: cybelangel-stix-api-openapi.yml
  format: yaml
  label: CybelAngel Stix API
  slug: cybelangel-stix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybelangel/openapi/cybelangel-stix-api-openapi.yml
- filename: cybelangel-threat-intelligence-api-openapi.yml
  format: yaml
  label: CybelAngel Threat Intelligence API
  slug: cybelangel-threat-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybelangel/openapi/cybelangel-threat-intelligence-api-openapi.yml
- filename: cybelangel-workspaces-api-openapi.yml
  format: yaml
  label: CybelAngel Workspaces API
  slug: cybelangel-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cybelangel/openapi/cybelangel-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cybelangel.com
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
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Feb 11 03:27:48 2027 GMT
  host: www.cybelangel.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 15:00:37 2027 GMT
  host: developers.cybelangel.com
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
- cert_expires: Jan 30 14:34:42 2027 GMT
  host: api.cybelangel.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CybelAngel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CybelAngel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: CybelAngel
provider_slug: cybelangel
slug: cybelangel-domain-security
source_filename: cybelangel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cybelangel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:27:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.cybelangel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:00:37 2027 GMT\n  hsts: null\n- host: api.cybelangel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 14:34:42 2027 GMT\n  hsts: null\ndomains:\n- domain: cybelangel.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cybelangel/security/cybelangel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cybersecurity
- Threat Intelligence
- External Attack Surface Management
- Data Breach Prevention
- Credential Intelligence
- Brand Protection
- Dark Web Monitoring
- Digital Risk Protection
- STIX
- Security Alerts
- Asset Inventory
- Audit Logs
---
