---
api_specs:
- filename: saas-alerts-events-api-openapi.yml
  format: yaml
  label: SaaS Alerts Events API
  slug: saas-alerts-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saas-alerts/openapi/saas-alerts-events-api-openapi.yml
- filename: saas-alerts-reports-api-openapi.yml
  format: yaml
  label: SaaS Alerts Reports API
  slug: saas-alerts-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saas-alerts/openapi/saas-alerts-reports-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: true
  domain: saasalerts.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: kaseya.com
  spf: true
hosts:
- cert_expires: Feb 21 00:54:15 2027 GMT
  host: www.saasalerts.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: help.saasalerts.kaseya.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- host: api.saasalerts.com
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SaaS Alerts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SaaS Alerts, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SaaS Alerts
provider_slug: saas-alerts
slug: saas-alerts-domain-security
source_filename: saas-alerts-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.saasalerts.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 00:54:15 2027 GMT\n  hsts: null\n- host: help.saasalerts.kaseya.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: false\n- host: api.saasalerts.com\n  https: false\ndomains:\n- domain: saasalerts.com\n  dnssec: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n- domain: kaseya.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/saas-alerts/security/saas-alerts-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- MSP
- SaaS Security
- Security Monitoring
- Threat Detection
- Microsoft 365
- Google Workspace
- MSSP
---
