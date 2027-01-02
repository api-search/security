---
api_specs:
- filename: apache-pdfbox-documents-api-openapi.yml
  format: yaml
  label: Apache PDFBox Documents API
  slug: apache-pdfbox-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-pdfbox/openapi/apache-pdfbox-documents-api-openapi.yml
- filename: apache-pdfbox-forms-api-openapi.yml
  format: yaml
  label: Apache PDFBox Forms API
  slug: apache-pdfbox-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-pdfbox/openapi/apache-pdfbox-forms-api-openapi.yml
- filename: apache-pdfbox-operations-api-openapi.yml
  format: yaml
  label: Apache PDFBox Operations API
  slug: apache-pdfbox-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-pdfbox/openapi/apache-pdfbox-operations-api-openapi.yml
- filename: apache-pdfbox-pages-api-openapi.yml
  format: yaml
  label: Apache PDFBox Pages API
  slug: apache-pdfbox-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-pdfbox/openapi/apache-pdfbox-pages-api-openapi.yml
- filename: apache-pdfbox-signatures-api-openapi.yml
  format: yaml
  label: Apache PDFBox Signatures API
  slug: apache-pdfbox-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-pdfbox/openapi/apache-pdfbox-signatures-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:root@apache.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apache.org
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: www.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: pdfbox.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apache PDFBox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache PDFBox, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache PDFBox
provider_slug: apache-pdfbox
slug: apache-pdfbox-domain-security
source_filename: apache-pdfbox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pdfbox.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-pdfbox/security/apache-pdfbox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Document Processing
- Java
- PDF
- Text Extraction
- Apache
- Open Source
---
