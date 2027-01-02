---
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "stratossl.digitalcertvalidation.com"
  - 0 issuewild "thawte.com"
  - 0 issuewild "volusion.digitalcertvalidation.com"
  - 0 issuewild "www.digicert.com"
  - 0 iodef "mailto:entsec-caa-monitoring@databricks.com"
  - 0 issue "1and1.digitalcertvalidation.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: databricks.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - miro
  - notion
  - openai
hosts:
- cert_expires: Jun 25 23:59:59 2027 GMT
  host: www.databricks.com
  hsts: true
  hsts_max_age: 31536000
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
name: MosaicML Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MosaicML, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: MosaicML
provider_slug: mosaicml
slug: mosaicml-domain-security
source_filename: mosaicml-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.databricks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: databricks.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"stratossl.digitalcertvalidation.com\"\n  - 0 issuewild \"thawte.com\"\n  - 0 issuewild \"volusion.digitalcertvalidation.com\"\n  - 0 issuewild \"www.digicert.com\"\n  - 0 iodef \"mailto:entsec-caa-monitoring@databricks.com\"\n  - 0 issue \"1and1.digitalcertvalidation.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  - notion\n  - openai\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mosaicml/security/mosaicml-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Foundation Models
- Model Training
- Pretraining
- Fine-Tuning
- LLM
- Generative AI
- PyTorch
- Distributed Training
- GPU
- Databricks
- DBRX
- Composer
- Streaming
- LLM Foundry
---
