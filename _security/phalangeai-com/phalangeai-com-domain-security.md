---
api_specs:
- filename: phalangeai-com-agent-api-openapi.yml
  format: yaml
  label: Phalange Agent API
  slug: phalangeai-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-agent-api-openapi.yml
- filename: phalangeai-com-catalog-api-openapi.yml
  format: yaml
  label: Phalange Catalog API
  slug: phalangeai-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-catalog-api-openapi.yml
- filename: phalangeai-com-changes-api-openapi.yml
  format: yaml
  label: Phalange Changes API
  slug: phalangeai-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-changes-api-openapi.yml
- filename: phalangeai-com-cities-api-openapi.yml
  format: yaml
  label: Phalange Cities API
  slug: phalangeai-com-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-cities-api-openapi.yml
- filename: phalangeai-com-compliance-api-openapi.yml
  format: yaml
  label: Phalange Compliance API
  slug: phalangeai-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-compliance-api-openapi.yml
- filename: phalangeai-com-openapi-json-api-openapi.yml
  format: yaml
  label: Phalange Openapi.json API
  slug: phalangeai-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-openapi-json-api-openapi.yml
- filename: phalangeai-com-paid-api-openapi.yml
  format: yaml
  label: Phalange Paid API
  slug: phalangeai-com-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-paid-api-openapi.yml
- filename: phalangeai-com-risk-summary-api-openapi.yml
  format: yaml
  label: Phalange Risk Summary API
  slug: phalangeai-com-risk-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-risk-summary-api-openapi.yml
- filename: phalangeai-com-usage-api-openapi.yml
  format: yaml
  label: Phalange Usage API
  slug: phalangeai-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-usage-api-openapi.yml
- filename: phalangeai-com-venues-api-openapi.yml
  format: yaml
  label: Phalange Venues API
  slug: phalangeai-com-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-venues-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: phalangeai.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 22:44:01 2027 GMT
  host: phalangeai.com
  hsts: false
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
name: Phalange Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phalange, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Phalange
provider_slug: phalangeai-com
slug: phalangeai-com-domain-security
source_filename: phalangeai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: phalangeai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 22:44:01 2027 GMT\n  hsts: false\ndomains:\n- domain: phalangeai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phalangeai-com/security/phalangeai-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Public Records
- AI
- Data Intelligence
- Open Data
---
