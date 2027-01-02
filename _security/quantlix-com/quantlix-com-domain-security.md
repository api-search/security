---
api_specs:
- filename: quantlix-com-a2a-api-openapi.yml
  format: yaml
  label: Quantlix A2a API
  slug: quantlix-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantlix-com/openapi/quantlix-com-a2a-api-openapi.yml
- filename: quantlix-com-ask-api-openapi.yml
  format: yaml
  label: Quantlix Ask API
  slug: quantlix-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantlix-com/openapi/quantlix-com-ask-api-openapi.yml
- filename: quantlix-com-contact-api-openapi.yml
  format: yaml
  label: Quantlix Contact API
  slug: quantlix-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantlix-com/openapi/quantlix-com-contact-api-openapi.yml
- filename: quantlix-com-content-api-openapi.yml
  format: yaml
  label: Quantlix Content API
  slug: quantlix-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantlix-com/openapi/quantlix-com-content-api-openapi.yml
- filename: quantlix-com-newsletter-api-openapi.yml
  format: yaml
  label: Quantlix Newsletter API
  slug: quantlix-com-newsletter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantlix-com/openapi/quantlix-com-newsletter-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: quantlix.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 09:34:51 2027 GMT
  host: quantlix.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quantlix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quantlix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Quantlix
provider_slug: quantlix-com
slug: quantlix-com-domain-security
source_filename: quantlix-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quantlix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 09:34:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: quantlix.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quantlix-com/security/quantlix-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Industrial
- Software Engineering
- Cloud
- Data Analytics
---
