---
api_specs:
- filename: pfsense-authentication-api-openapi.yml
  format: yaml
  label: pfSense Authentication API
  slug: pfsense-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pfsense/openapi/pfsense-authentication-api-openapi.yml
- filename: pfsense-firewall-aliases-api-openapi.yml
  format: yaml
  label: pfSense Firewall Aliases API
  slug: pfsense-firewall-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pfsense/openapi/pfsense-firewall-aliases-api-openapi.yml
- filename: pfsense-firewall-apply-api-openapi.yml
  format: yaml
  label: pfSense Firewall Apply API
  slug: pfsense-firewall-apply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pfsense/openapi/pfsense-firewall-apply-api-openapi.yml
- filename: pfsense-firewall-rules-api-openapi.yml
  format: yaml
  label: pfSense Firewall Rules API
  slug: pfsense-firewall-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pfsense/openapi/pfsense-firewall-rules-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "comodoca.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pfsense.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pfrest.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 11 22:11:26 2027 GMT
  host: www.pfsense.org
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  2 12:11:21 2027 GMT
  host: pfrest.org
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: pfsense.local
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: pfSense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pfSense, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: pfSense
provider_slug: pfsense
slug: pfsense-domain-security
source_filename: pfsense-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pfsense.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 22:11:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pfrest.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 12:11:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: pfsense.local\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: pfsense.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: pfrest.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pfsense/security/pfsense-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Firewall
- Network Security
- Router
- VPN
- Open Source
- FreeBSD
- Netgate
---
