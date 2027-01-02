---
api_specs:
- filename: legalfournier-com-api-openapi.json
  format: json
  label: Legal Fournier Agent Commerce API API
  slug: legal-fournier-agent-commerce-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legalfournier-com/openapi/_original/legalfournier-com-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: legalfournier.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 03:38:49 2027 GMT
  host: legalfournier.com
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
name: Legal Fournier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Legal Fournier, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Legal Fournier
provider_slug: legalfournier-com
slug: legalfournier-com-domain-security
source_filename: legalfournier-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: legalfournier.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 03:38:49 2027 GMT\n  hsts: false\ndomains:\n- domain: legalfournier.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/legalfournier-com/security/legalfournier-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Legal Services
- Immigration
- Tax
- Real Estate
- Business Advisory
- Spain
---
