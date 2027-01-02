---
api_specs:
- filename: imperva-account-management-api-openapi.yml
  format: yaml
  label: Imperva Account Management API
  slug: imperva-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperva/openapi/imperva-account-management-api-openapi.yml
- filename: imperva-administration-api-openapi.yml
  format: yaml
  label: Imperva Administration API
  slug: imperva-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperva/openapi/imperva-administration-api-openapi.yml
- filename: imperva-auth-api-openapi.yml
  format: yaml
  label: Imperva Auth API
  slug: imperva-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperva/openapi/imperva-auth-api-openapi.yml
- filename: imperva-conf-api-openapi.yml
  format: yaml
  label: Imperva Conf API
  slug: imperva-conf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperva/openapi/imperva-conf-api-openapi.yml
- filename: imperva-ddos-for-networks-test-alerts-api-openapi.yml
  format: yaml
  label: Imperva DDoS for Networks Test Alerts API
  slug: imperva-ddos-for-networks-test-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperva/openapi/imperva-ddos-for-networks-test-alerts-api-openapi.yml
- filename: imperva-ddos-protection-for-individual-ips-api-openapi.yml
  format: yaml
  label: Imperva DDoS Protection for Individual IPs API
  slug: imperva-ddos-protection-for-individual-ips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperva/openapi/imperva-ddos-protection-for-individual-ips-api-openapi.yml
- filename: imperva-experimental-api-openapi.yml
  format: yaml
  label: Imperva Experimental API
  slug: imperva-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperva/openapi/imperva-experimental-api-openapi.yml
- filename: imperva-integrations-api-openapi.yml
  format: yaml
  label: Imperva Integrations API
  slug: imperva-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperva/openapi/imperva-integrations-api-openapi.yml
- filename: imperva-login-protect-api-openapi.yml
  format: yaml
  label: Imperva Login Protect API
  slug: imperva-login-protect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperva/openapi/imperva-login-protect-api-openapi.yml
- filename: imperva-management-api-openapi.yml
  format: yaml
  label: Imperva Management API
  slug: imperva-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperva/openapi/imperva-management-api-openapi.yml
- filename: imperva-site-management-api-openapi.yml
  format: yaml
  label: Imperva Site Management API
  slug: imperva-site-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperva/openapi/imperva-site-management-api-openapi.yml
- filename: imperva-status-api-openapi.yml
  format: yaml
  label: Imperva Status API
  slug: imperva-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperva/openapi/imperva-status-api-openapi.yml
- filename: imperva-traffic-statistics-and-logs-api-openapi.yml
  format: yaml
  label: Imperva Traffic Statistics and Logs API
  slug: imperva-traffic-statistics-and-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperva/openapi/imperva-traffic-statistics-and-logs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: imperva.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: thalesgroup.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - cisco
  - docusign
  - stripe
hosts:
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: www.imperva.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 18:50:23 2027 GMT
  host: docs-cybersec.thalesgroup.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 04:26:39 2027 GMT
  host: api.imperva.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Imperva Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Imperva, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Imperva
provider_slug: imperva
slug: imperva-domain-security
source_filename: imperva-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.imperva.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs-cybersec.thalesgroup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:50:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.imperva.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 04:26:39 2027 GMT\n  hsts: null\ndomains:\n- domain: imperva.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: thalesgroup.com\n  dnssec:\
  \ true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - cisco\n  - docusign\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imperva/security/imperva-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Security
- Cybersecurity
- WAF
- DDoS Protection
- API Security
- Bot Management
- Data Security
- Cloud Security
---
