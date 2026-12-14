<table>
<colgroup>
<col style="width: 31%" />
<col style="width: 4%" />
<col style="width: 13%" />
<col style="width: 7%" />
<col style="width: 21%" />
<col style="width: 21%" />
</colgroup>
<thead>
<tr class="header">
<th colspan="3">Eastern Institute of Technology</th>
<th colspan="3"></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td colspan="3"></td>
<td colspan="3"></td>
</tr>
<tr class="even">
<td colspan="6"><h1 id="evaluating-and-redesigning-diwa-learning-systems-aws-migration-a-focus-on-reliability-security-and-cost-efficiency">Evaluating and Redesigning Diwa Learning Systems' AWS Migration: A Focus on Reliability, Security and Cost Efficiency</h1>
<p>By</p></td>
</tr>
<tr class="odd">
<td colspan="6"></td>
</tr>
<tr class="even">
<td>Programme title</td>
<td colspan="5">Masters in Information Technology</td>
</tr>
<tr class="odd">
<td>Course code and title</td>
<td colspan="5">ITPG8.550 Cloud Based IT Solutions</td>
</tr>
<tr class="even">
<td>Lecturer name</td>
<td colspan="5">Dr Md. Akbar Hossain</td>
</tr>
<tr class="odd">
<td>Assessment title</td>
<td colspan="5">Evaluating and redesigning Diwa Learning Systems' AWS migration in a responsible way.</td>
</tr>
<tr class="even">
<td>Due date</td>
<td colspan="5">23 November 2026</td>
</tr>
<tr class="odd">
<td colspan="6"><p><strong>PLAGIARISM DECLARATION</strong></p>
<p><strong>Plagiarism is a breach of EIT academic regulations</strong>. Penalties range from a warning to suspension or expulsion, as identified in the Student Handbook.</p>
<p>In signing this declaration, you acknowledge that you understand:</p>
<ul>
<li><p>what constitutes plagiarism</p></li>
<li><p>that all work submitted for assessment may be screened for plagiarism</p></li>
<li><p>that this assessment will not be graded if it is found to contain any AI generated content, including output from generative tools such as ChatGPT, paraphrasing tools such as Grammarly, translation tools, or other grammar checking tools</p></li>
<li><p>that any allegations of plagiarism will be handled according to the EIT Academic Integrity Procedure</p></li>
</ul>
<p><strong>I declare that the work submitted is my own work.</strong></p></td>
</tr>
<tr class="even">
<td colspan="2">Name</td>
<td colspan="2">ID</td>
<td>Signature</td>
<td>Date</td>
</tr>
<tr class="odd">
<td colspan="2">Suchitra Biswas</td>
<td colspan="2">2026005224</td>
<td>[Signed in original]</td>
<td>22.11.2026</td>
</tr>
</tbody>
</table>

# Assessment cover sheet

Add this cover sheet to your assessment submission as the first page.

| **Ākonga Name:**      | Suchitra Biswas                                                                                                       | **Ākonga ID:** | 2026005224 |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------|----------------|------------|
| **Assessment Title:** | Evaluating and Redesigning Diwa Learning Systems' AWS Migration: A Focus on Reliability, Security and Cost Efficiency | **Date:**      | 22.11.2026 |

# Use of GenAI Tools in this assessment:

Please list the GenAI tools you used in this assessment and explain how you used them to meet the learning outcomes of this assessment.

| **Assessment Component**                                              | **List the GenAI tools you used and explain how you used these tools in this assessment** |
|-----------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| Analysing the Task                                                    | Microsoft Copilot                                                                         |
| Generating Ideas/ Brainstorming                                       | Microsoft Copilot                                                                         |
| Sourcing Information                                                  | Microsoft Copilot & EIT Library                                                           |
| Writing the Assessment                                                | X                                                                                         |
| Critical Analysis and Developing the Argument                         | X                                                                                         |
| Translation                                                           | X                                                                                         |
| Research Methodology                                                  | X                                                                                         |
| Analysing Data and Calculations                                       | Microsoft Copilot                                                                         |
| Generating Creative Content (e.g., images, videos)                    | Microsoft Copilot                                                                         |
| Formatting, Editing, and Proofreading (e.g. using MSWord / Grammarly) | MSWord                                                                                    |

# Support Services

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr class="header">
<th>We encourage you to use the Academic Learning Advisors to achieve the best possible grade for your assessment. <em>Tick relevant boxes to record ākonga support services you used for this assessment.</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>☐ I did not access Academic Learning Advisor support</p>
<p>☐ I used Academic Learning Advisor support</p>
<p>☐ I used another non-EIT source of support <em>(please outline below):</em></p></td>
</tr>
<tr class="even">
<td><strong>Additional Notes/Comments:</strong></td>
</tr>
<tr class="odd">
<td></td>
</tr>
</tbody>
</table>

**Ākonga confirmation:**

I confirm that the above information is accurate and that my use of GenAI tools complies with [institutional policies](https://www.eit.ac.nz/students/current-students/important-policies-and-procedures/).

| **Name:** | Suchitra Biswas | **Date:** | 22.11.2026 |
|-----------|-----------------|-----------|------------|

ITPG8.550

Cloud-Based IT Solutions

Assignment Two

# Evaluating and Redesigning Diwa Learning Systems' AWS Migration: A Focus on Reliability, Security and Cost Efficiency

## Abstract

The purpose of this report is to evaluate the migration of Diwa Learning Systems LMS (Genyo) to the AWS cloud infrastructure in 2020. The results from this analysis are compared to the peer-reviewed literature and four issues are identified: the ability to scale during examination periods, the ability to recover databases, privacy of children's data and cost commitments. Although Diwa's platform is built for its own use, it does not fully demonstrate the reliability, privacy controls and cost sustainability of its platform through the existing evidence in the public domain.

**Keywords:** cloud computing, AWS, e-learning, auto scaling, high availability, data privacy, cost optimisation, cloud migration

## Table of Contents

- [Abstract](#abstract)
- [Introduction](#introduction)
- [Literature Review](#literature-review)
  - [Elasticity and auto-scaling](#elasticity-and-auto-scaling)
  - [Cloud E-learning and migration](#cloud-e-learning-and-migration)
  - [Resilience and Recovery](#resilience-and-recovery)
  - [Privacy and Security](#privacy-and-security)
  - [Cost optimization](#cost-optimization)
- [Case Background and Why AWS](#case-background-and-why-aws)
- [Multi-Layered Cloud Architecture Framework](#multi-layered-cloud-architecture-framework)
- [Top Challenges and Solutions](#top-challenges-and-solutions)
  - [Scaling for Exam Peaks](#scaling-for-exam-peaks)
  - [Fault isolation without recovery](#fault-isolation-without-recovery)
  - [Security and children's data](#security-and-childrens-data)
  - [Seasonal demand and cost commitments](#seasonal-demand-and-cost-commitments)
- [Critical Evaluation of the Proposed Design](#critical-evaluation-of-the-proposed-design)
- [Implementation Guidelines](#implementation-guidelines)
- [Conclusion](#conclusion)
- [References](#references)

## Introduction

In 2020, Diwa Learning Systems, a Philippines-based K-12 educational services provider, moved its Genyo learning management system (LMS) to AWS because of the need for digital learning during the pandemic. AWS estimates that the migration was completed in just over two months with over 300,000 users currently on the platform, with performance sustained at two to three times normal demand, and that Diwa achieved estimated savings of 50% compare to on-premises infrastructure (Amazon Web Services \[AWS\], n.d.-a).

The case is a vendor report, so the case results are critically evaluated. While the report claims that the architecture of Diwa meets the demand profile, the published case has limited information on the issue of resilience, privacy and cost sustainability of the platform, which are critical as it is used to store children's information. The report covers the literature review, the case, a proposed architecture, challenges with solutions, a design evaluation and implementation, applying AWS Academy Cloud Foundations (AWS Academy, n.d.).

## Literature Review

### Elasticity and auto-scaling

Mell and Grance (2011) have identified rapid elasticity and measured service as two of the key characteristics of cloud computing. While the former pertains to modification of computing power according to demand, the latter refers to measurement of resource usage. The optimal approach for implementing scalability varies according to the workload, as mentioned by Alharthi et al. (2024). These researchers have compared the approaches of threshold-based and machine learning methods and pointed out the advantages of predictive scaling. However, according to Lorido-Botran et al. (2014), prediction accuracy is dependent upon the workload.

### Cloud E-learning and migration

As noted by Eljak et al. (2024) in their review of 154 studies, architectural factors (27%) and performance factors (18%) have been most extensively discussed. Hence, this raises the question of how much attention has been paid to security and compliance. As indicated by Jamshidi et al. (2013), cloud migration may necessitate architectural changes, and migration tools are not very developed. This justifies Diwa's choice but also points to certain challenges related to its short migration process.

### Resilience and Recovery

The AWS Well-Architected Reliability pillar recommends bulkhead isolation as a means of minimizing the consequences of failure (AWS, n.d.-b). According to AWS (2021), there are four disaster recovery strategies that are becoming increasingly costly: backup and restore, pilot light, warm standby, and multi-site active-active. Isolation and recovery are thus two separate architectural considerations.

### Privacy and Security

The study conducted by Sanfilippo et al. (2023) discovered third-party integration in the LMS ecosystems with no clear disclosure of students' data privacy issues. Similarly, the study conducted by Santos et al. (2024) found that security and regulatory compliance were among the crucial factors influencing the adoption of cloud computing in the education sector. The Data Privacy Act of 2012 in the Philippines mandates that the personal information controller be accountable for the personal data processed by third parties, and the mandatory breach notification period is 72 hours (National Privacy Commission \[NPC\], 2016).

### Cost optimization

Based on AWS (n.d.-c), there is a 72% discount available for Savings Plans and Reserved Instances, 90% for Spot Instances, and 40% higher price performance for Graviton Processors, but these are the maximum discounts offered by vendors. The long-term commitment can limit flexibility, making them poorly suited to highly variable workloads.

## Case Background and Why AWS

Diwa has been serving schools in the Philippines for over four decades now. Prior to 2020, Genyo was mainly used in classrooms and computer labs, and the coronavirus pandemic accelerated the migration process much faster than planned. In July 2020, having already initiated the migration process in 2019, Diwa partnered with AWS, as well as with its partner Cloud Ready Technologies, to redesign Genyo before the September school openings (AWS, n.d.-a).

The reasons that prompted AWS selection in the case include speed, scalability, and agility: developers were trained by AWS; AWS architects suggested strategies for managing the load during exams; and AWS claimed cost savings in managing databases. However, the case does not consider any other providers; hence, there is little evidence in support of the selection rationale.

## Multi-Layered Cloud Architecture Framework

Diwa's architecture (Figure 1) involves stateless web and application servers, scaled with EC2 Auto Scaling behind Elastic Load Balancing, separated from isolated database groups that serve a few schools each, and shared storage using Amazon FSx for Windows File Server (AWS, n.d.-a). This case does not provide the whole topology diagram; however, the placement of path-based routing is my inference, since it is usually a load balancer's function. The architecture of Figure 2 uses a four-tiered model: access tier (Route 53 and the load balancer), application tier (Auto Scaling instances in private subnets spanning two AZs), data tier (Multi-AZ databases and file storage) and governance tier (identity, encryption, monitoring, backups and budgets). It uses Cloud Foundations Modules 3 (Global Infrastructure), 4 (Security), 5 (Networking), 6 (Compute), 8 (Databases) and 9 (Architecture).

**Figure 1**

*Reconstructed AWS Architecture of Diwa's Genyo Platform*

![Reconstructed Genyo architecture](diwa/media/image3.png)

**Figure 2**

*Proposed Resilient and Secure AWS Architecture for Genyo*

![Proposed Genyo architecture](diwa/media/image4.png)

## Top Challenges and Solutions

### Scaling for Exam Peaks

Not only does Diwa's stateless layer confirm elasticity research (Modules 6 and 10), but also its Auto Scaling approach – a mechanism that automatically scales based on traffic – could be a bit "slow" to react to sudden traffic surges due to the time it takes for new instances to be launched and processed health checks. A hybrid scaling approach would be appropriate as examinations are planned. The proposed plan is as follows: 30 minutes prior to examinations, increase capacity with a change of school calendar; implement target tracking based on requests per instance for changes that are not anticipated; load test at 3 times the normal load before each semester begins.

### Fault isolation without recovery

Having just a few schools per database limits the impact of a database failure (Module 9: Architecture), but it does not recover the data. It is unclear from the case whether the databases are managed, self-managed on EC2, or distributed across Availability Zones (Module 3: Global Infrastructure), and having lots of small databases means extra patching and backup and maintenance work. Solution: If compatible, deploy each database on Amazon RDS Multi-AZ (Module 8: Databases) such that a failure of a zone results in automatic failover (proposed RTO of less than 15 minutes, subject to testing), with automatic backups and point-in-time recovery (proposed RPO of less than 15 minutes, subject to testing). Snapshots of the databases taken and copied to a second region give disaster backup and restore capabilities, which AWS (2021) states will be hours (target of less than four hours).

### Security and children's data

According to the Shared Responsibility Model, AWS takes care of the underlying infrastructure, while Diwa has to take care of the identity, data, and application (Module 4: Security). Not enough information is provided on the control mechanisms in the case study regarding privacy and security, which means it is an evidence gap but not a lack of control mechanisms, and this is very important since many people who will be using the system are children.

**Solution:** IAM should have the least privilege and multi-factor authentication (Module 4). All personal information should be encrypted using AWS KMS with keys, and all data should be transferred using HTTPS protocol (Module 4). Application/database tiers should be placed in private subnets. Only necessary traffic should be allowed in the security groups, from the load balancer to the application server and from the application server to the database (Module 5: Networking).

### Seasonal demand and cost commitments

The Case does not have a base cost for case parts, components or labour, so a 50% saving cannot be verified. Reserved Instances are a good option for consistent usage, but school usage is seasonal, so unused commitments may increase costs. Solution: Commit only to baseline capacity, use On-Demand instances for exam peaks, and set budget alerts (Modules 2 and 6).

## Critical Evaluation of the Proposed Design

The design (shown in Fig. 2) that I propose is not something that I have built or load-tested yet and was evaluated against the Well-Architected Framework (AWS, n.d.-b). Private subnets and security groups might minimize exposure (Module 5), and CloudWatch in combination with scheduled scaling could help manage exam peaks (Module 10).

The design has some drawbacks, too. First, it stays within a region, which means that if there's an issue, a regional outage could affect the platform and the restoring snapshots could take hours, AWS (2021). Secondly, this resilience could increase operating costs as it is based on a primary-and-standby configuration per school-group, which adds database cost and administration, and a NAT gateway per zone, which adds running cost. Thirdly, it assumes that the databases are compatible with Amazon RDS, that Genyo is deployed across the zones – which has not been verified. Fourthly, the design does not contain any content caching, which can decrease load on the exam time (Amazon CloudFront (Module 5) for example). Finally, the scaling and recovery targets are recommendations which have not yet been tried. The next steps involve load testing (at 3x normal demand), failover drills and costing in the AWS Pricing Calculator.

## Implementation Guidelines

Migration studies have shown that there are limitations in migration tooling and migration-related risks (Jamshidi et al., 2013) and so it is advisable to make the changes gradually. Weeks 1-4 is for establishing a baseline of the current situation and a privacy impact assessment. Week 5-8: Establish the Figure 2 environment and experiment with it with two or three schools. Week 9-12: Conduct load testing (3x demand), conduct failover/rollback, conduct a security check; roll-out in school groups with failover/rollback plans, review budgets quarterly. The following will be used to measure the success of the delivery: 95th percentile of response time against 3 times the normal demand, recovery time against the targets and cost per active learner.

The effectiveness of the design can be determined through operations after implementation. CloudWatch (Module 10) can be used to monitor CPU metrics, database connections and requests for scaling purposes and to alert personnel to operational problems. Failover and incident runbook drills for the proposed recovery goals should be performed at regular intervals, and regular restores should help ensure these goals are being met. Budget alarms (Module 2) can alert to cost changes in a timely fashion.

## Conclusion

Diwa’s case highlights that statelessness, Load Balancing, and Auto Scaling can accommodate a two or three-fold increase in demand. However, the critical evaluation of the results indicates that resilience, security and long-term cost sustainability remain unverified in the published case study. Multi-AZ databases, recovery tests, privacy-by-design baselines and baseline-only costs can improve the platform’s reliability, security and cost efficiency.

**Lessons learned.** A success story from the vendor company is only a start, not independent proof. Evaluating the proposed design showed that resilience brings cost and complexity trade-offs. The proposed recovery goals need to be tested to verify whether they can be achieved.

## References

Alharthi, S., Alshamsi, A., Alseiari, A., & Alwarafy, A. (2024). Auto-scaling techniques in cloud computing: Issues and research directions. *Sensors, 24*(17), Article 5551. https://doi.org/10.3390/s24175551

Amazon Web Services. (n.d.-a). *Diwa delivers digital learning with 24x7 access for over 300,000 learners* \[Case study\]. https://aws.amazon.com/solutions/case-studies/diwa-aws-case-study/

Amazon Web Services. (n.d.-b). *AWS Well-Architected Framework*. https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html

Amazon Web Services. (n.d.-c). *Amazon EC2 cost and capacity*. https://aws.amazon.com/ec2/cost-and-capacity

Amazon Web Services. (2021). *Disaster recovery of workloads on AWS: Recovery in the cloud* \[White paper\]. https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.pdf

AWS Academy. (n.d.). *AWS Academy Cloud Foundations* \[Course materials\]. Amazon Web Services. https://awsacademy.instructure.com/

Data Privacy Act of 2012, Rep. Act No. 10173 (Philippines). https://www.privacy.gov.ph/data-privacy-act/

Eljak, H., Ibrahim, A. O., Saeed, F., Hashem, I. A. T., Abdelmaboud, A., Syed, H. J., Abulfaraj, A. W., Ismail, M. A. B., & Elsafi, A. (2024). E-learning-based cloud computing environment: A systematic review, challenges, and opportunities. *IEEE Access, 12*, 7329–7355. https://doi.org/10.1109/ACCESS.2023.3339250

Jamshidi, P., Ahmad, A., & Pahl, C. (2013). Cloud migration research: A systematic review. *IEEE Transactions on Cloud Computing, 1*(2), 142–157. https://doi.org/10.1109/TCC.2013.10

Lorido-Botran, T., Miguel-Alonso, J., & Lozano, J. A. (2014). A review of auto-scaling techniques for elastic applications in cloud environments. *Journal of Grid Computing, 12*(4), 559–592. https://doi.org/10.1007/s10723-014-9314-7

Mell, P., & Grance, T. (2011). *The NIST definition of cloud computing* (NIST Special Publication 800-145). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-145

National Privacy Commission. (2016). *Implementing rules and regulations of Republic Act No. 10173, known as the Data Privacy Act of 2012*. https://ldr.senate.gov.ph/sites/default/files/2022-03/IRR-of-the-DPA.pdf

Sanfilippo, M. R., Apthorpe, N., Brehm, K., & Shvartzshnaider, Y. (2023). Privacy governance not included: Analysis of third parties in learning management systems. *Information and Learning Sciences, 124*(9/10). https://doi.org/10.1108/ILS-04-2023-0033

Santos, A., Martins, J., Pestana, P. D., Gonçalves, R., São Mamede, H., & Branco, F. (2024). Factors affecting cloud computing adoption in the education context—Systematic literature review. *IEEE Access, 12*, 71641–71674. https://doi.org/10.1109/ACCESS.2024.3400862
