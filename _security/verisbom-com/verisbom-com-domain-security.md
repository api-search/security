---
api_specs:
- filename: verisbom-com-analyze-api-openapi.yml
  format: yaml
  label: VeriSBOM Analyze API
  slug: verisbom-com-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisbom-com/openapi/verisbom-com-analyze-api-openapi.yml
- filename: verisbom-com-badge-api-openapi.yml
  format: yaml
  label: VeriSBOM Badge API
  slug: verisbom-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisbom-com/openapi/verisbom-com-badge-api-openapi.yml
- filename: verisbom-com-check-api-openapi.yml
  format: yaml
  label: VeriSBOM Check API
  slug: verisbom-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisbom-com/openapi/verisbom-com-check-api-openapi.yml
- filename: verisbom-com-passes-api-openapi.yml
  format: yaml
  label: VeriSBOM Passes API
  slug: verisbom-com-passes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisbom-com/openapi/verisbom-com-passes-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: verisbom.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 23:14:34 2027 GMT
  host: verisbom.com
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
name: VeriSBOM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VeriSBOM, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: VeriSBOM
provider_slug: verisbom-com
slug: verisbom-com-domain-security
source_filename: verisbom-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verisbom.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:14:34 2027 GMT\n  hsts: false\ndomains:\n- domain: verisbom.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verisbom-com/security/verisbom-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- SBOM
- Software Supply Chain Security
- EU Cyber Resilience Act
- Vulnerability Management
- License Compliance
- CycloneDX
- SPDX
- Compliance
---
