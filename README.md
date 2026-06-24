# T12 - SLAs & SLOs for Reliability

## Overview

This project explains Service Level Agreements (SLAs) and Service Level Objectives (SLOs), which are essential concepts in Site Reliability Engineering (SRE) and cloud-based systems.

## What is an SLA?

A Service Level Agreement (SLA) is a formal agreement between a service provider and a customer that defines the expected level of service.

### Example SLA
- Service Availability: 99.9%
- Support Response Time: Within 1 hour
- Compensation: Service credits if SLA is violated

## What is an SLO?

A Service Level Objective (SLO) is an internal reliability target used by engineering teams to maintain service quality.

### Example SLO
- API Availability: 99.95%
- Average Response Time: Less than 200ms
- Error Rate: Less than 0.1%

## SLA vs SLO

| Feature | SLA | SLO |
|----------|----------|----------|
| Purpose | Customer commitment | Internal target |
| Audience | Customers | Engineering teams |
| Penalty | Yes | No |
| Legal Agreement | Yes | No |
| Goal | Define promised service | Measure reliability |

## Reliability Targets

### Availability Target
- SLO: 99.95% uptime
- SLA: 99.9% uptime

### Latency Target
- 95% of requests completed within 200ms

### Error Rate Target
- Less than 0.1% failed requests

## Why Reliability Matters

Reliability ensures:
- Better user experience
- Reduced downtime
- Improved customer trust
- Faster incident response

## Example Scenario

An online shopping application may define:

### SLA
- 99.9% monthly uptime

### SLO
- 99.95% uptime
- Response time below 200ms
- Error rate below 0.1%

If the SLO is missed, engineers investigate issues before the SLA is violated.

## Conclusion

SLAs and SLOs help organizations define, measure, and improve service reliability. SLOs guide engineering decisions, while SLAs establish commitments to customers.