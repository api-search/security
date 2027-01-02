---
api_specs:
- filename: getdmarcpulse-com-badge-api-openapi.yml
  format: yaml
  label: DMARCPulse Badge API
  slug: getdmarcpulse-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getdmarcpulse-com/openapi/getdmarcpulse-com-badge-api-openapi.yml
- filename: getdmarcpulse-com-check-api-openapi.yml
  format: yaml
  label: DMARCPulse Check API
  slug: getdmarcpulse-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getdmarcpulse-com/openapi/getdmarcpulse-com-check-api-openapi.yml
- filename: getdmarcpulse-com-compare-api-openapi.yml
  format: yaml
  label: DMARCPulse Compare API
  slug: getdmarcpulse-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getdmarcpulse-com/openapi/getdmarcpulse-com-compare-api-openapi.yml
- filename: getdmarcpulse-com-live-audit-api-openapi.yml
  format: yaml
  label: DMARCPulse Live Audit API
  slug: getdmarcpulse-com-live-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getdmarcpulse-com/openapi/getdmarcpulse-com-live-audit-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: getdmarcpulse.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 23:13:32 2027 GMT
  host: getdmarcpulse.com
  hsts: false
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
name: DMARCPulse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DMARCPulse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: DMARCPulse
provider_slug: getdmarcpulse-com
slug: getdmarcpulse-com-domain-security
source_filename: getdmarcpulse-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getdmarcpulse.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:13:32 2027 GMT\n  hsts: false\ndomains:\n- domain: getdmarcpulse.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getdmarcpulse-com/security/getdmarcpulse-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- DMARC
- SPF
- DKIM
- BIMI
- Email Security
- DNS
- Email Authentication
---
