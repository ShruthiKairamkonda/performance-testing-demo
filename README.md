# Performance Testing Demo
JMeter/LoadRunner approach by Shruthi Kairamkonda: workload modeling, ramp-up design, SLA assertions, bottleneck reporting.
## Sample plan
- Baseline: 50 users, 5-min ramp, 15-min steady state
- Stress: step +25 users every 5 min until error rate >1% or p95 > SLA
- Report: throughput, p50/p95/p99, error %, slowest transactions, recommendations
See sample-plan.jmx notes and report-template.md. Public endpoints only.
