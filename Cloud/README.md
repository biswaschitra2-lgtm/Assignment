# Evaluating and redesigning Diwa Genyo (LMS) on AWS

**Suchitra Biswas** · ITPG8.550 Cloud Based IT Solutions · Academic case study

How can an online learning platform handle exam traffic without paying for peak capacity all year? This case study evaluates Genyo’s 2020 AWS migration and proposes changes to protect student data and keep exams running through infrastructure failures.

[![Diwa Genyo poster showing the proposed AWS architecture, four challenges and validation plan](poster.png)](poster.png)

[Full-size poster](poster.png) · [PDF](Diwa-Genyo.pdf) · [Editable PowerPoint](Diwa-Genyo.pptx)

## Case at a glance

[The AWS case study](https://aws.amazon.com/solutions/case-studies/diwa-aws-case-study/) describes a migration completed in under two months for a platform serving more than **300,000 learners** in the Philippines. AWS reports estimated savings of about **50%** compared with on-premises infrastructure. Those savings have not been independently verified.

The proposed design uses **2–3 times normal traffic** as an exam-day planning scenario. Load testing would establish how much demand the platform can actually handle.

## Proposed AWS architecture



Amazon Route 53 directs users to an Application Load Balancer. The load balancer distributes requests across stateless EC2 instances in private subnets in two Availability Zones. Amazon FSx for Windows File Server provides shared storage. Each school group has a primary RDS database and a standby in the other zone.

## Four design decisions

| Challenge | Proposed response |
| --- | --- |
| Exam peaks | Add capacity 30 minutes before scheduled exams. Use target tracking based on requests per instance as traffic changes. |
| Database recovery | Use RDS Multi-AZ for failover and copy snapshots to a second Region. Test whether local failover meets both the recovery time and data loss targets of under 15 minutes. |
| Children’s data | Restrict access through least-privilege IAM policies, MFA and private subnets. Use KMS for encryption at rest and HTTPS in transit. Include a 72-hour notification step for qualifying breaches in the incident response plan. |
| Seasonal spending | Commit only to stable baseline usage. Use On-Demand capacity for exam peaks and set AWS Budgets alerts. |

## Trade-offs

Two Availability Zones reduce the impact of a zone failure. **A regional outage could still interrupt exams for hours** while the team restores snapshots in another Region. That recovery path needs a separate test and timeline.

A standby database for each school group and a NAT gateway in each zone add recurring costs. The team also needs to confirm RDS compatibility with Genyo and assess whether caching with CloudFront would reduce application load.

## Validation plan

- [ ] Simulate three times normal demand and measure the 95th-percentile response time during exam sign-in and submission.
- [ ] Run a database failover drill and a separate cross-Region restore. Record downtime and the age of the latest recovered transaction for each test.
- [ ] Model ordinary weeks and exam weeks in the [AWS Pricing Calculator](https://calculator.aws/). Compare monthly cost per learner, including standby databases and NAT gateways.

## References

- Alharthi et al. (2024). [Auto-scaling techniques in cloud computing: Issues and research directions](https://doi.org/10.3390/s24175551).
- AWS. [Diwa delivers digital learning with 24x7 access for over 300,000 learners](https://aws.amazon.com/solutions/case-studies/diwa-aws-case-study/).
- AWS (2021). [Disaster recovery of workloads on AWS](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.pdf).
- AWS. [Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html).
- AWS. [Amazon EC2 cost and capacity](https://aws.amazon.com/ec2/cost-and-capacity/).
- National Privacy Commission (2016). [Implementing rules and regulations of the Data Privacy Act of 2012](https://privacy.gov.ph/).
