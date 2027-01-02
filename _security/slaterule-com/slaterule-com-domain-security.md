---
api_specs:
- filename: slaterule-com-openapi.yml
  format: yaml
  label: SlateRule Public API
  slug: slaterule-com
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-openapi.yml
- filename: slaterule-com-verisbom-openapi.yml
  format: yaml
  label: VeriSBOM Public API
  slug: slaterule-com-verisbom
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-verisbom-openapi.yml
- filename: slaterule-com-dmarcpulse-openapi.yml
  format: yaml
  label: DMARCPulse Public API
  slug: slaterule-com-dmarcpulse
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-dmarcpulse-openapi.yml
- filename: slaterule-com-eaapulse-openapi.yml
  format: yaml
  label: EAAPulse Public API
  slug: slaterule-com-eaapulse
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-eaapulse-openapi.yml
- filename: slaterule-com-scriptvouch-openapi.yml
  format: yaml
  label: ScriptVouch Public API
  slug: slaterule-com-scriptvouch
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-scriptvouch-openapi.yml
- filename: slaterule-com-signetroom-openapi.yml
  format: yaml
  label: SignetRoom Public API
  slug: slaterule-com-signetroom
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-signetroom-openapi.yml
- filename: slaterule-com-breachrate-openapi.yml
  format: yaml
  label: BreachRate Public API
  slug: slaterule-com-breachrate
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-breachrate-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: slaterule.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 23:13:26 2027 GMT
  host: slaterule.com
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
name: SlateRule Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SlateRule, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SlateRule
provider_slug: slaterule-com
slug: slaterule-com-domain-security
source_filename: slaterule-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: slaterule.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:13:26 2027 GMT\n  hsts: false\ndomains:\n- domain: slaterule.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slaterule-com/security/slaterule-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Security
- Compliance
- Web Trust
- Security Ratings
- SBOM
- DMARC
- Accessibility
- PCI DSS
- Trust Center
- MCP
---
