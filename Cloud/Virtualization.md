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
<td colspan="6"><h1 id="virtualization-in-cloud-computing-benefits-security-risks-and-modern-applications">virtualization in Cloud Computing: Benefits, Security Risks and Modern Applications</h1>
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
<td colspan="5">virtualization in Cloud Computing: Benefits, Security Risks and Modern Applications</td>
</tr>
<tr class="even">
<td>Due date</td>
<td colspan="5">27 October 2026</td>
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
<td>26.10.2026</td>
</tr>
</tbody>
</table>

# Assessment cover sheet

Add this cover sheet to your assessment submission as the first page.

| **Ākonga Name:**      | Suchitra Biswas                                                                     | **Ākonga ID:** | 2026005224 |
|-----------------------|-------------------------------------------------------------------------------------|----------------|------------|
| **Assessment Title:** | virtualization in Cloud Computing: Benefits, Security Risks and Modern Applications | **Date:**      | 26.10.2026 |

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

| **Name:** | Suchitra Biswas | **Date:** | 26.10.2026 |
|-----------|-----------------|-----------|------------|

ITPG8.550

Cloud-Based IT Solutions

Assignment One

# Virtualization in Cloud Computing: Benefits, Security Risks and Modern Applications

## Abstract

Virtualization is one of the most important technologies that enables the viability of cloud computing, enabling logical resources like processor, memory, storage and networks to be shared across multiple virtual environments. This can lower hardware costs and improve resource utilization and flexibility. Shared infrastructure, however, brings its own security, privacy and performance issues as vulnerabilities can impact several services. In this report, the National Institute of Standards and Technology (NIST) definition of cloud computing is reviewed along with nine selected academic studies. It covers virtualization technology, advantages, disadvantages, performance and current applications. There are definite operational advantages indicated in the literature, but the studies vary in methods and in environment, making it difficult to make direct comparisons. The report states that virtualization is still relevant for cloud computing, but the relevance is dependent on the security, management and workload needs, and further comparative study should be carried out in integrated environments.

**Keywords:** *virtualization, cloud computing, virtual machine, hypervisor, cloud security, privacy, cloud architecture*

## Table of Contents

- [Abstract](#abstract)
- [Introduction](#introduction)
- [Background](#background)
- [Literature Review](#literature-review)
  - [Virtualization Technology, Tools and Architecture](#virtualization-technology-tools-and-architecture)
  - [Benefits of Virtualisation](#benefits-of-virtualisation)
  - [Security and Privacy Risks](#security-and-privacy-risks)
  - [Performance and Modern Applications](#performance-and-modern-applications)
- [Critical Analysis and Research Gaps](#critical-analysis-and-research-gaps)
- [Discussion](#discussion)
- [Conclusion](#conclusion)
- [References](#references)

## Introduction

Cloud computing has changed the way IT resources are utilized in organizations. Computing services are provided over a network to organizations as needed, instead of buying their own dedicated server to run each application. One such technology that makes this possible is virtualization. In layperson terms, it allows one physical computer to function as multiple computers. Multiple operating systems and applications can run on shared hardware such as processor, memory, storage and network through virtual machines. This can reduce the cost, ease the management and enable the resources to be reallocated faster than in a physical system. If there is more than one virtual system that relies on a single host or management platform, however, a security breach can impact multiple services. Hence, this paper discusses the technical, architectural, security and application aspects of virtualization.

## Background

The National Institute of Standards & Technology (NIST) defines cloud computing as a model for enabling ubiquitous, convenient, and on-demand network access to a shared pool of configurable computing resources such as networks, servers, storage, applications and services (Mell & Grance, 2011). NIST defines five characteristics as on-demand self-service, broad network access, resource pooling, rapid elasticity and measured service. There is a strong relationship between resource pooling and virtualization concepts; resources can be allocated and reallocated between physical and virtual resources as needed. NIST also describes a software layer of abstraction above the physical layer of servers, storage and networking resources (Mell & Grance, 2011). According to Masdari et al. (2013), virtualization is one approach to server consolidation and cost savings through sharing physical resources across multiple workloads.

## Literature Review

### Virtualization Technology, Tools and Architecture

According to Chen et al. (2020), virtualization is the ability to run multiple logical computers on physical computers. A Virtual Machine Monitor (VMM), also known as a hypervisor, controls virtual machines and physical resources and can provide isolation between virtual machines. Xen, KVM, VMware, Hyper-V and Docker are key technologies, according to the same study. Xen and KVM are open source; VMware and Hyper-V are enterprise products; Docker containers are described as more portable than standard VMs.

Host-based, storage-device-based and Storage Area Network (SAN)-based approaches are demonstrated as methods for virtualizing storage by Hu et al. (2015). SAN virtualization can optimize storage capacity and central management. Morariu et al. (2016) extend virtualization to industrial scenarios, with manufacturing workloads deployed in a private cloud while physical robots remain on the shop floor.

These studies examine different levels of virtualization. Chen et al. (2020) focus on computing resources, virtual machines and containers, while Hu et al. (2015) extend the idea to storage. Morariu et al. (2016) apply virtualization in an industrial private-cloud setting. Together, they show that virtualization can be applied to computing, storage and application workloads according to environmental requirements.

### Benefits of Virtualisation

A major benefit mentioned in the literature is resource efficiency. According to Masdari et al. (2013), server consolidation eliminates the need for multiple servers for performing a single purpose and may also help to reduce infrastructure costs. Hu et al. (2015) offer comparable advantages for storage virtualization, such as centralized management, optimal use of storage space and simplified migration from one storage platform to another.

Li et al. (2023) cite additional advantages with Desktop-as-a-Service (DaaS). DaaS allows users to access centrally hosted desktops from a variety of devices and can be used to support business continuity, support disaster recovery and reduce infrastructure costs. Flexibility, scalability, fault tolerance, high availability, energy efficiency and easier recovery in manufacturing are identified by Morariu et al. (2016).

While these studies show benefits, the benefits depend on the type of virtualization in question. In this respect, the studies pay attention to server consolidation and cost (Masdari et al., 2013), storage utilization and management (Hu et al., 2015), access and continuity (Li et al., 2023), and flexibility and resilience (Morariu et al., 2016). Therefore, virtualization does not necessarily provide the same benefits in all cases, and it depends on the resource and operating environment.

### Security and Privacy Risks

Security is still an issue of concern. Live VM migration is noted as a potential risk by Chen et al. (2020), as VM information may be exposed during migration broadcast over a network or VM escape can occur when software escapes to the host system. Sri Nagesh et al. (2017) indicate that direct control can decrease when computing and storage move outside an organization. They also discuss insecure hypervisors and vulnerable information remaining in VM snapshots.

Luo et al. (2014) offer a more general overview of threats pertaining to access control, denial-of-service attacks, virtual networking, security management and privacy issues. Requests can be misused to waste shared resources, and to impact other users on the same platform. Suggested controls include VM isolation, access control, vulnerability checks, monitoring, secure migration, integrity checks and encryption.

Overall, these studies identify risks at different levels, showing that virtualization security requires both technical and management controls.

### Performance and Modern Applications

Cloud Desktops heavily depend on the network performance in server-side virtualization, along with protocols like VNC, RDP and SPICE. Li et al. (2023) speak about how these technologies will be one of the solutions. The experimental results of Morariu et al. (2016) demonstrate that overhead is around 20% for event propagation, and around 30% if two resource agents are running the same workload. This means that virtualization might introduce some measurable performance degradation, especially in real-time systems.

Kong (2020) demonstrates the use of virtualization in digital library management; Lambropoulos et al. (2026) examine virtualization, along with cloud and edge computing in financial services, and highlight the benefits of operational and cost improvements, and regulatory, security and organizational challenges.

The evidence and the strength of the studies vary. However, Li et al. (2023) and Kong (2020) focus more on applications, Morariu et al. (2016) focus more on measurable performance, and Lambropoulos et al. (2026) focus more on the cloud-edge and organization. Since the studies are based on varying technologies and environments, it is not possible to directly compare the results. They show, however, that cost and functionality are not the only factors at play with virtualization; performance and the environment must be considered as well.

## Critical Analysis and Research Gaps

The literature reviewed is very supportive of virtualization, while there are a number of shortcomings. Firstly, the studies are conducted in different ways and settings. The broader analysis is done by Chen et al. (2020) and Sri Nagesh et al. (2017); Kong (2020) has a limited scope on one library environment, and Morariu et al. (2016) provide experimental data. This means that the conclusions reached may not be equally well-supported by measurement and observation, and direct comparisons are difficult.

Secondly, Chen et al. (2020) state that Docker containers are more portable than traditional VMs but offer limited discussion about security in Docker containers. Portability alone is not enough to make a choice between containers and traditional VMs; security, isolation, resource consumption and performance must also be compared.

Lastly, Lambropoulos et al. (2026) point to a more general research gap in virtualization research. This is also reflected in the studies discussed in this paper, as VMs, containers, storage virtualization, DaaS, manufacturing private clouds and cloud-edge systems are frequently studied in isolation from each other. Future research must investigate these technologies under similar real-world conditions and compare them using common metrics for security, privacy, performance, resilience, interoperability and cost.

## Discussion

There is a clear literature that says that there is a trade-off between efficiency and risk. Although virtualization can maximize the use of hardware, lower hardware expenses, make for easier management and recovery, it can also focus security and performance risks on shared resources.  
  
Insecure migration, DoS attacks, management shortcomings and virtual-network vulnerabilities are areas that need to be addressed beyond logical separation. The features of isolation, monitoring, access control and secure configuration are mentioned by Chen et al. (2020), Sri Nagesh et al. (2017) and Luo et al. (2014). This means virtualization security is a multi-layered management challenge.  
  
Performance must also be taken into account. Morariu et al. (2016) demonstrate measurable overhead in a real-time manufacturing system. Their results show this performance trade-off: providing flexibility and using resources more effectively may be accomplished via virtualization, but at a cost. The appropriateness of this will depend on the benefits versus the overhead that will be generated with a given workload.

There are also different virtualization approaches and cloud delivery/deployment models to address other problems: virtual machines (VMs) solve OS separation, storage virtualization solves centralized data management, containers solve portability, DaaS solves remote desktops, and private-cloud virtualization solves industrial workloads. These technologies should not be treated as direct replacements for one another.

NIST offers the broader cloud framework with concepts like resource pooling and rapid elasticity, and the academic papers illustrate the benefits, risks and performance implications of virtualization (Mell & Grance, 2011). They connect cloud concepts with operational evidence.

## Conclusion

Virtualization is still important to cloud computing because physical resources can be managed and made available as virtual services. The literature identifies benefits including server consolidation, improved storage management, flexibility, DaaS and support for different cloud applications. Virtualization, however, also poses security, privacy and performance issues like escape from virtual machines, insecure migration, DoS attacks, inadequate management, multi-tenancy and virtual network threats.

There are pros and cons to virtualization. Resource sharing can provide benefit in terms of efficiency and cost reduction, but concentrate security/performance risks. Its suitability is dependent on workload, as VMs, containers, storage virtualization, DaaS and private cloud all have different requirements.

To achieve success in virtualization, there should be a balance between efficiency, security, privacy, performance and management. Empirical studies should be conducted in the future to compare contemporary virtualization technologies, across similar operating environments, with common metrics of security, performance, resilience, interoperability and cost. This would give more assurance in determining best practices for cloud deployments.

## References

Chen, L., Xian, M., Liu, J., & Wang, H. (2020). Research on Virtualization Security in Cloud Computing. *IOP Conference Series: Materials Science and Engineering*, *806*(1), 012027. https://doi.org/10.1088/1757-899X/806/1/012027

Hu, Y. Y., Wang, L., & Zhang, X. D. (2015). Cloud Storage Virtualization Technology and its Architecture. *Applied Mechanics and Materials*, *713–715*, 2435–2439. https://doi.org/10.4028/www.scientific.net/AMM.713-715.2435

Kong, J. (2020). Research on IT Management and Service of Small and Medium Sized Libraries Based on Cloud Computing and Virtualization Technology. *Journal of Physics: Conference Series*, *1648*(4), 042067. https://doi.org/10.1088/1742-6596/1648/4/042067

Lambropoulos, G., Mitropoulos, S., & Douligeris, C. (2026). Emerging Technologies in Financial Services: From Virtualization and Cloud Infrastructures to Edge Computing Applications. *Computers*, *15*(1), 41. https://doi.org/10.3390/computers15010041

Li, F., Guo, T., Li, X., Wang, J., Xia, Y., & Ma, Y. (2023). Transportation of Service Enhancement Based on Virtualization Cloud Desktop. *Electronics*, *12*(7), 1572. https://doi.org/10.3390/electronics12071572

Luo, X., Yang, L., Hao, D., Liu, F., & Wang, D. (2014). On Data and Virtualization Security Risks and Solutions of Cloud Computing. *Journal of Networks*, *9*(3), 571–581. https://doi.org/10.4304/jnw.9.3.571-581

Masdari, M., Zebardast, B., & Lotfi, Y. (2013). Towards virtualization in cloud computing. *International Journal of Advanced Research in Computer Science, 4*(8).

Mell, P., & Grance, T. (2011). *The NIST definition of cloud computing* (NIST Special Publication 800-145). National Institute of Standards and Technology.

https://doi.org/10.6028/NIST.SP.800-145

Morariu, O., Morariu, C., & Borangiu, T. (2016). Shop-floor resource virtualization layer with private cloud support. *Journal of Intelligent Manufacturing*, *27*(2), 447–462. https://doi.org/10.1007/s10845-014-0878-7

Sri Nagesh, O., Kumar, T., & Vedula, V. R. (2017). A Survey on Security Aspects of Server Virtualization in Cloud Computing. *International Journal of Electrical and Computer Engineering (IJECE)*, *7*(3), 1326-1336. https://doi.org/10.11591/ijece.v7i3.pp1326-1336
