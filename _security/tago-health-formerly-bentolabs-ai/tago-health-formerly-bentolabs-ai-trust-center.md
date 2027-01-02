---
certification_count: 1
certifications:
- HIPAA
description: ''
kind: trust-center
layout: security
name: Tago Health Trust Center
name_suffix: Trust Center
overview: Tago Health maintains a public trust center documenting HIPAA compliance.
provider_name: Tago Health
provider_slug: tago-health-formerly-bentolabs-ai
slug: tago-health-formerly-bentolabs-ai-trust-center
source_filename: tago-health-formerly-bentolabs-ai-trust-center.yml
source_heading: Trust Center
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nprobe: true\nsource: https://trust.tagohealth.com/\nurl: https://trust.tagohealth.com/\nhost: trust.tagohealth.com\nplatform: self-hosted-or-unknown\nplatform_evidence: Trust center footer \"Monitored and Powered by\" links to https://oneleet.com/ (utm_content=trust.tagohealth.com)\ncompany: BentoLabs AI Inc.\nwebsite: https://tagohealth.com\ncontact: security@bentolabs.ai\nframeworks:\n- name: SOC 2\n  source: https://trust.tagohealth.com/\n  badge: In progress\n- name: HIPAA\n  source: https://trust.tagohealth.com/\n  badge: Compliant\ncertifications:\n- HIPAA\ncertifications_previously_read:\n- SOC 2\n- HIPAA\nsubprocessors:\n- name: Google Cloud Platform\n- name: OpenAI\n  purpose: Call audio and transcripts from Tago's voice agent on calls to insurance payers; HIPAA-eligible Realtime API under a signed BAA\n- name: Plivo\n  purpose: Phone numbers, call metadata and call audio for calls that Tago's voice agent places to insurance\
  \ payers; under a signed BAA\n- name: Stedi\n  purpose: Real-time insurance eligibility checks (270/271); test data only today\nsubprocessor_count: 4\ncontrol_categories:\n- name: Access Control and Authorization\n  controls: 15\n- name: Data Management and Protection\n  controls: 13\n- name: Disaster Recovery\n  controls: 8\n- name: Email Security\n  controls: 3\n- name: Endpoint Security\n  controls: 5\n- name: Infrastructure Security\n  controls: 11\n- name: Monitoring and Incident Response\n  controls: 9\n- name: Organizational Security\n  controls: 27\n- name: Risk Management\n  controls: 6\n- name: Vulnerability Management\n  controls: 4\nevidence:\n- source: https://tagohealth.com/trust\n  keywords:\n  - soc 2\n  - hipaa\n  - trust center\n- source: https://trust.tagohealth.com/\n  keywords:\n  - SOC 2 In progress\n  - HIPAA Compliant\n  - Subprocessors\ncompliance_notes:\n  SOC 2: In progress (tagohealth.com/trust and trust center); not recorded as a held certification\n  HIPAA:\
  \ Compliant\n  note: SOC 2 Type II is shown as \"In progress\" on both tagohealth.com/trust and the trust center, so it is not recorded as a held certification. HIPAA is shown as \"Compliant\". The previous probe listed\n    SOC 2 as a certification from a keyword match.\nnote: Trust center footer \"Monitored and Powered by\" links to https://oneleet.com/ (utm_content=trust.tagohealth.com). Oneleet is not in the schema platform vocabulary.\nresources: https://trust.tagohealth.com/?tab=documents\n"
source_yaml_url: https://artifacts.apis.io/tago-health-formerly-bentolabs-ai/security/tago-health-formerly-bentolabs-ai-trust-center.yml
summary_line: HIPAA
tags:
- Revenue Cycle
- Claims Management
- Denial Management
- A/R Recovery
- Practice Management Integration
trust_url: https://trust.tagohealth.com/
---
