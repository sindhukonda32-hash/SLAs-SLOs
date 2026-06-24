# Research Documentation: SLAs & SLOs

## Introduction

Reliability is one of the most important characteristics of modern software systems. Organizations use SLAs and SLOs to define and measure service quality.

---

## Service Level Agreement (SLA)

An SLA is a formal agreement between a service provider and customers that specifies expected service performance.

### Characteristics
- Customer-facing
- Defines service commitments
- May include penalties
- Often part of contracts

### Example
A cloud provider guarantees:
- 99.9% uptime per month
- Support response within 1 hour

---

## Service Level Objective (SLO)

An SLO is an internal reliability goal used by engineering teams.

### Characteristics
- Internal target
- Measurable
- Helps monitor system health
- Supports reliability improvements

### Example
- 99.95% availability
- Average latency below 200ms
- Error rate below 0.1%

---

## Relationship Between SLA and SLO

SLOs are usually stricter than SLAs.

Example:

| Metric | SLO | SLA |
|----------|----------|----------|
| Availability | 99.95% | 99.9% |

This buffer allows teams to fix problems before violating customer agreements.

---

## Reliability Metrics

### Availability
Measures service uptime.

Formula:

Availability (%) = (Total Time - Downtime) / Total Time × 100

Example:

- Total Time = 30 Days
- Downtime = 30 Minutes

Availability = 99.93%

---

### Latency

Measures response time.

Example:
- 95% requests under 200ms

---

### Error Rate

Measures failed requests.

Example:
- Less than 0.1% failures

---

## Benefits of SLAs and SLOs

- Improved reliability
- Better customer satisfaction
- Faster incident detection
- Clear operational goals
- Improved monitoring strategies

---

## Real-World Example

Online Banking Application

SLA:
- 99.9% uptime

SLO:
- 99.95% uptime
- Transaction success rate > 99.99%
- API response time < 150ms

---

## Conclusion

SLAs define promises to customers, while SLOs define internal reliability goals. Together they help organizations maintain dependable and high-performing systems.