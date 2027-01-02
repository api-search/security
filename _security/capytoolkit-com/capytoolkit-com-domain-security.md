---
api_specs:
- filename: capytoolkit-com-audit-api-openapi.yml
  format: yaml
  label: CapyToolkit Audit API
  slug: capytoolkit-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-audit-api-openapi.yml
- filename: capytoolkit-com-brand-kit-api-openapi.yml
  format: yaml
  label: CapyToolkit Brand Kit API
  slug: capytoolkit-com-brand-kit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-brand-kit-api-openapi.yml
- filename: capytoolkit-com-capture-api-openapi.yml
  format: yaml
  label: CapyToolkit Capture API
  slug: capytoolkit-com-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-capture-api-openapi.yml
- filename: capytoolkit-com-company-api-openapi.yml
  format: yaml
  label: CapyToolkit Company API
  slug: capytoolkit-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-company-api-openapi.yml
- filename: capytoolkit-com-company-profile-api-openapi.yml
  format: yaml
  label: CapyToolkit Company Profile API
  slug: capytoolkit-com-company-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-company-profile-api-openapi.yml
- filename: capytoolkit-com-epr-api-openapi.yml
  format: yaml
  label: CapyToolkit Epr API
  slug: capytoolkit-com-epr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-epr-api-openapi.yml
- filename: capytoolkit-com-eu-tenders-api-openapi.yml
  format: yaml
  label: CapyToolkit Eu Tenders API
  slug: capytoolkit-com-eu-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-eu-tenders-api-openapi.yml
- filename: capytoolkit-com-pay-transparency-api-openapi.yml
  format: yaml
  label: CapyToolkit Pay Transparency API
  slug: capytoolkit-com-pay-transparency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-pay-transparency-api-openapi.yml
- filename: capytoolkit-com-pdf-accessibility-api-openapi.yml
  format: yaml
  label: CapyToolkit Pdf Accessibility API
  slug: capytoolkit-com-pdf-accessibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-pdf-accessibility-api-openapi.yml
- filename: capytoolkit-com-pdf-api-openapi.yml
  format: yaml
  label: CapyToolkit PDF API
  slug: capytoolkit-com-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-pdf-api-openapi.yml
- filename: capytoolkit-com-permits-api-openapi.yml
  format: yaml
  label: CapyToolkit Permits API
  slug: capytoolkit-com-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-permits-api-openapi.yml
- filename: capytoolkit-com-ppwr-api-openapi.yml
  format: yaml
  label: CapyToolkit Ppwr API
  slug: capytoolkit-com-ppwr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-ppwr-api-openapi.yml
- filename: capytoolkit-com-recall-api-openapi.yml
  format: yaml
  label: CapyToolkit Recall API
  slug: capytoolkit-com-recall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-recall-api-openapi.yml
- filename: capytoolkit-com-score-api-openapi.yml
  format: yaml
  label: CapyToolkit Score API
  slug: capytoolkit-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-score-api-openapi.yml
- filename: capytoolkit-com-seo-api-openapi.yml
  format: yaml
  label: CapyToolkit Seo API
  slug: capytoolkit-com-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-seo-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: capytoolkit.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Mar  2 19:06:31 2027 GMT
  host: api-market.capytoolkit.com
  hsts: null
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
name: CapyToolkit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CapyToolkit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: CapyToolkit
provider_slug: capytoolkit-com
slug: capytoolkit-com-domain-security
source_filename: capytoolkit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api-market.capytoolkit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 19:06:31 2027 GMT\n  hsts: null\ndomains:\n- domain: capytoolkit.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capytoolkit-com/security/capytoolkit-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Company Data
- Compliance
- Web Audits
- PDF
- Data Extraction
- SEO
- Developer Tools
---
