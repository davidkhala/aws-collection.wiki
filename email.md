# AWS SES


SES 可以完全不使用 SMTP


AuthN
- 只需要做Domain Identity验证
    - 一旦example.com验证完成，所有`*@example.com`都会当sender
    - 和Graph API不同，不需要做sender email在Exchange Online里做license entitlement校验

## Questionnaire for prosition
- Sending domain (e.g., example.com)
- Estimated daily/monthly email volume
- Email type (transactional vs. marketing) & sample content/use case
- Website URL & contact email for bounce/complaint handling

