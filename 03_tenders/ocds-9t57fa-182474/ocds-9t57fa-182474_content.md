Glenwood Office Park
Cnr. Oberon & Sprite Streets
Faerie Glen 0043
PO Box 73000, Lynnwood Ridge 0040
Tel: (012) 845-2000 – Fax: (012) 348-
1089
Website: www.idt.org.za
Request for Quotation
RFQ Number: IDT-HO-ICT- PRF DraaS -15-12 2026
Description: PROCUREMENT FOR THE DISASTER RECOVERY AS A SERVICE (DRaaS)
Closing Date and Time: 22 December 2026 @12:00PM
Submission of quotations: All quotations must by email to Quotations@idt.org.za be
submitted on or before the closing date and time
stipulated above. All quotations received after the closing date and time will not be
considered.
Compulsory returnable documents that must be submitted with the response for this quotation
are the following:
1. Name of Company __________________________________________________
2. National Treasury Central Supplier Database number MAAA__________________
3. Unique SARS Tax Compliance Pin Number (submit valid letter)
4. Duly completed and signed: SDB 4 (Bidder’s Declaration), attached in this RFQ document.
5. Duly completed and signed: SDB 6.1 (Preference Points Claim Form in Terms of The
Preferential Procurement Regulations 2022), attached in this RFQ document.
DETAILED SPECIFICATIONS/ TERMS OF REFERENCE FOR THIS RFQ
1. BACKGROUND
The Independent Development Trust (IDT) hosts its server workloads on a managed, VMware-
based private cloud platform (currently BCX OneCloud). To improve business continuity and
resilience, IDT requests quotations from suitably qualified service providers for a fully managed
Disaster Recovery as a Service (DRaaS) solution for ten (10) production servers, including IT
Service Continuity Management (ITSCM) and scheduled disaster recovery testing, for a period of
twelve (12) months. The requirement is detailed below.
1. SCOPE OF REQUIREMENT
The service provider must replicate the production servers listed in Table 1 to a geographically
separate disaster recovery (DR) site within the Republic of South Africa, located at least twenty
(20) kilometres from IDT’s primary hosting facility at the Telkom Hub Data Centre, 61 Oak Avenue,
Highveld, Centurion, and must be able to recover them there in the event of a disaster, cyber
incident, or extended outage at the primary site. The service provider must also provide, and price,
the replication link(s) between IDT’s primary hosting environment and the proposed DR
1

environment. IDT requires a mandatory maximum Recovery Time Objective (RTO) of four (4)
hours for all in-scope servers, as specified in requirement 3.1.3.
Table 1: Servers in scope for DR replication
Operating RAM Storage
No Server Ref Database vCPU
System Application ID (GB) (GB)
Windows Server Great Plains 2018 Microsoft SQL
1. DR-SRV-01 32 64 6 061
2012R2 Database Server Server
Windows Server Great Plains 2018
1. DR-SRV-02 N/A 24 128 837
2012R2 Application Server
Management
Windows Server
1. DR-SRV-03 Reporter for Great N/A 4 8 370
2008R2
Plains
Windows Server Exchange Server
1. DR-SRV-04 N/A 32 64 8 657
2012R2 2013 EX02
Windows Server Primary Domain
1. DR-SRV-05 N/A 8 8 300
2022 Controller
Windows Server File Server
1. DR-SRV-06 N/A 24 16 15 353
2008R2
Windows Server VMS, Requisitions Microsoft SQL
1. DR-SRV-07 8 16 2 124
2008 SQL02 Server Server
SAGE 300 Server Microsoft SQL
Windows Server
1. DR-SRV-08 Server 6 24 1 258
2022
Enterprise
Windows Server Intranet Server
1. DR-SRV-09 N/A 4 8 250
2008R2
Windows Server Netwrix Audit
1. DR-SRV-10 N/A 6 24 850
2008R2 Software
TOTAL (10 servers) 148 360 36 060
Notes to Table 1:
• Sizing reflects the current production allocation. Storage is currently provisioned on a
performance tier with an average response time of approximately 15 ms; DR storage must be
of equal or better performance.
• Server host names, IP addresses, network configuration and other detailed technical
information will be disclosed to the appointed service provider only, subject to a signed non-
disclosure agreement.
• Bidders must price for the total sizing above and indicate the unit rates that will apply if servers
or capacity are added or removed during the contract.
• Servers 3, 6, 7, 9 and 10 run Windows Server 2008 / 2008 R2, servers 1, 2 and 4 run Windows
Server 2012 R2, and server 4 runs Microsoft Exchange Server 2013; these products are out
of vendor support. Bidders must confirm, per server, that the proposed replication, recovery
and EDR tooling supports the installed operating system and application, and where it does
not, propose and price an alternative protection method.
• Servers 1, 7 and 8 host Microsoft SQL Server databases. The SQL Server edition and core
count for servers 1 and 7 will be confirmed by IDT during the due diligence / clarification
process.
2

1. TECHNICAL REQUIREMENTS AND COMPLIANCE SCHEDULE
Bidders must indicate compliance with each requirement below (Comply / Not Comply) and
reference the section of their proposal where it is addressed. A “Not Comply” response to a
requirement marked (M) will result in disqualification.
Comply / Bidder
Ref Requirement Not Comment /
Comply Proposal Ref
3.1 DR replication and platform
(M) Hypervisor-level replication of all ten (10) servers
in Table 1 to a geographically separate DR site /
availability zone located within the Republic of South
Africa. The proposed DR data centre must be located
at least twenty (20) kilometres (straight-line distance)
3.1.1 from the Telkom Hub Data Centre, 61 Oak Avenue,
Highveld, Centurion, South Africa. Bidders must state
the physical address of the proposed DR data centre
and its distance from the Telkom Hub Data Centre. A
DR site located less than 20 km from the Telkom Hub
Data Centre will be deemed non-compliant.
(M) Replication must be compatible with IDT’s current
VMware-based hosting environment and must not
require changes to the guest operating systems or
applications. Where the proposed tooling cannot
3.1.2
support a listed legacy operating system without
changes, the bidder must state this and propose an
alternative protection method (see Notes to Table 1);
this will not on its own constitute a "Not Comply".
(M) Recovery Time Objective (RTO). The service
provider must commit to a maximum RTO of four (4)
hours for the complete DR environment comprising
all ten (10) production servers listed in Table 1.
The RTO is measured from the time IDT formally
declares a disaster and instructs the service provider
to invoke the DR service, until all in-scope servers
have been recovered at the DR site, required network
connectivity has been established, the servers are
operational in the prescribed recovery sequence, and
3.1.3 the environment is available to IDT for
application/service validation.
The service provider must provide configurable
replication intervals per server. The committed RTO
will form part of the final Service Level Agreement.
Compliance with the four (4) hour RTO must be
demonstrated during the commissioning DR test
(3.7.2) and each scheduled DR test (3.5.2). Failure to
achieve the RTO will require a root-cause analysis
and corrective action plan, and may attract service
level penalties in terms of the final SLA.
(M) DR compute and DR storage equal to the full
capacity specified in Table 1 (148 vCPU / 360 GB
3.1.4
RAM / 36 060 GB storage) must be reserved and
available for immediate use on DR invocation.
Application-consistent protection for the Microsoft
3.1.5 SQL Server workloads (Servers 1, 7 and 8) and the
Microsoft Exchange Server 2013 workload (Server 4).
Encryption and compression of all replication traffic in
3.1.6
transit; data at rest at the DR site must be encrypted.
3

Comply / Bidder
Ref Requirement Not Comment /
Comply Proposal Ref
Retention of multiple point-in-time recovery points for
each server for a minimum of seven (7) days,
including protected (immutable) copies, to enable
3.1.7
recovery to a clean point in time prior to a cyber or
ransomware incident. Bidders must state the number
of recovery points and retention period offered.
3.2 Recovery orchestration
(M) Automated failover with predefined recovery
runbooks, including server start-up ordering and
3.2.1
dependency sequencing for multi-server application
stacks.
(M) Failback and re-synchronisation of recovered
3.2.2 workloads to the primary site once normal operations
resume, without data loss.
Planned (non-disruptive) migration of protected
3.2.3
servers between sites for maintenance purposes.
Self-service portal allowing authorised IDT officials to
3.2.4 view replication health and status, and to initiate
failover / failback.
3.3 Security and network at the DR site
(M) Network security controls at the DR site
equivalent to production, including firewall, micro-
3.3.1
segmentation and intrusion detection / prevention
(IDS/IPS).
Endpoint Detection and Response (EDR) anti-virus on
all DR servers, monitored by a Security Operations
3.3.2 Centre (SOC). Where the EDR product does not
support a legacy operating system, the bidder must
state this and propose compensating controls.
Internet breakout from the DR environment (minimum
5 Mbps, uncontended), with the option to increase
bandwidth during a DR invocation. Bidders must
3.3.3 recommend the bandwidth required to support IDT
users and services (including Exchange mail flow)
during an invocation and quote the unit rate for
additional bandwidth (Pricing Schedule Item 13).
(M) Replication link(s): the service provider must
provide, manage and price dedicated, secure
replication link(s) between IDT’s primary hosting
environment at the Telkom Hub Data Centre,
Centurion, and the proposed DR environment.
Bidders must specify the link type, bandwidth,
3.3.4 redundancy, carrier and SLA, and demonstrate that
the proposed bandwidth is sufficient to achieve the
initial full synchronisation, ongoing replication of all in-
scope servers, and the four (4) hour RTO (3.1.3). Link
costs (once-off installation and monthly recurring)
must be quoted in the Pricing Schedule (Items 10 and
11).
Compliance with the Protection of Personal
Information Act (POPIA); all IDT data must remain
3.3.5 within South Africa. The appointed service provider
must sign an operator agreement with IDT in terms of
section 21 of POPIA.
4

Comply / Bidder
Ref Requirement Not Comment /
Comply Proposal Ref
(M) User and service access during invocation: the
solution must provide secure remote / VPN access for
IDT users to the recovered environment, and the
3.3.6
bidder must describe how DNS, IP addressing and
Exchange mail flow (MX records) will be redirected to
the DR site within the four (4) hour RTO.
Access to the primary environment: bidders must
state the access, agents, network hand-off and co-
operation required from IDT’s current hosting provider
3.3.7
(BCX OneCloud) to establish replication. IDT will
facilitate the required engagement with the incumbent
hosting provider.
3.4 Licensing
All replication / DR software licensing required for the
3.4.1
ten (10) servers.
Microsoft Windows Server licensing (SPLA or
3.4.2
equivalent) for the DR servers.
Microsoft SQL Server licensing for the DR instances
(Servers 1, 7 and 8), unless the bidder confirms that
3.4.3
IDT’s existing licensing (licence mobility) may be
used.
3.5 IT Service Continuity Management (ITSCM) and DR testing
(M) Development and ongoing maintenance of an IT
3.5.1 Service Continuity / DR plan and step-by-step
recovery runbooks for all servers in scope.
(M) Planned DR tests: two (2) tests in a Year,
including application validation with IDT and a written
3.5.2 test report with measured RTO results (including
recovery start/end times) against the mandatory four
(4) hour RTO, and remediation actions.
DR readiness assessment identifying recovery
3.5.3
dependencies, gaps and risks.
Expert coordination and recovery support during an
3.5.4
actual disaster or major outage.
3.6 Managed services, monitoring and reporting
24/7/365 monitoring of replication health with
3.6.1
automated alerting and escalation.
Operating system support, patching and monitoring of
DR servers while they are running at the DR site,
3.6.2
including Active Directory and SQL Server support
during invocation.
Monthly service report covering replication health,
3.6.3
incidents and capacity.
Bidders must state their service levels (response and
3.6.4 resolution times per priority) and the support
escalation matrix.
3.7 Implementation
Project plan and timeline for onboarding, initial full
synchronisation and handover, including the
3.7.1 estimated duration of the initial synchronisation of
approximately 36 TB and whether offline data seeding
is proposed.
5

Comply / Bidder
Ref Requirement Not Comment /
Comply Proposal Ref
(M) A successful commissioning DR test before the
service is accepted and before monthly billing starts.
The commissioning test will only be deemed
successful if the service provider demonstrates
3.7.2
recovery of the complete in-scope DR environment
within the mandatory four (4) hour RTO (3.1.3).
Failure to do so constitutes failure of the
commissioning acceptance criteria.
As-built documentation, low-level design and
3.7.3
knowledge transfer to IDT ICT staff.
(M) Implementation and successful commissioning
must be completed within sixty (60) calendar days of
3.7.4
the issue of the purchase order, unless otherwise
agreed in writing by IDT.
1. CONTRACT PERIOD AND COMMERCIAL CONDITIONS
• Contract period: twelve (12) months from the date of successful commissioning.
• Pricing: prices must be firm for the twelve (12) months.
• Consumption-based pricing: where any component is billed on consumption (e.g. per hour
or per GB), bidders must give the unit rates and an estimated monthly cost based on Table 1.
IDT will use the estimate for price evaluation.
• Billing: monthly in arrears, starting only after IDT accepts the commissioning DR test.
• Renewal: the contract will not renew automatically. Any extension is subject to IDT’s Supply
Chain Management processes.
• Exclusions and assumptions: bidders must list all exclusions, assumptions and customer
dependencies (e.g. application licensing, OS upgrades and data migration). Replication link(s)
between IDT’s primary hosting environment and the DR environment are part of the service
provider’s scope and may not be listed as a customer dependency or exclusion. Any costs not
quoted will be borne by the service provider.
• Due diligence: if a technical due diligence is needed to confirm sizing, its cost must be
included in the once-off implementation price.
• Implementation period: implementation and successful commissioning must be completed
within sixty (60) calendar days of the purchase order (requirement 3.7.4).
• Service credits: failure to meet the four (4) hour RTO during a DR test or actual invocation,
or to meet agreed service levels, will attract service credits against the monthly service fee,
as set out in the final SLA. Bidders must state their proposed service credit regime.
• DR invocation costs: bidders must state all costs (if any) that apply on a DR invocation and
while IDT operates from the DR site, and include these in Pricing Schedule Item 14. Costs not
stated will be borne by the service provider.
• Unit rates: bidders must provide a rate card (per vCPU, per GB RAM, per GB storage, per
server and per Mbps, per month) that will apply to additions or reductions in capacity during
the contract. The rate card is not included in the evaluated total.
• Termination and exit: on expiry or termination, the service provider must support an orderly
exit, return any IDT data on request and securely destroy all IDT data, replicas and recovery
points, and provide IDT with a certificate of destruction within thirty (30) days.
• Evaluation: responses will be evaluated in three stages: (1) administrative compliance and
the Mandatory Qualifying Criteria (Section 6); (2) technical compliance with all requirements
marked (M) in Section 3; and (3) price and specific goals in terms of SBD 6.1. Only bidders
that pass stages 1 and 2 will proceed to stage 3.
6

1. PRICING SCHEDULE
Bidders must complete the pricing schedule below (amounts excluding VAT, for the full twelve (12)
month contract period) and attach a detailed monthly cost breakdown per line item.
Item Description
Ref (Costing must include growth up to 5% VCPU, Qty Cost
5% RAM and 10% Storage)
Once-off implementation and onboarding (design,
1. configuration, initial full synchronisation, 1
commissioning DR test, documentation)
DR compute – reserved capacity for 10 servers
1. 12 months
(148 vCPU / 360 GB RAM)
DR replicated storage – 36 060 GB (equal or better
1. 12 months
performance than primary)
10 x 12
1. Replication / DR software licensing (per server)
months
10 x 12
1. Microsoft Windows Server licensing for DR servers
months
Microsoft SQL Server licensing for DR instances – 3 x 12
6.
Servers 1, 7 and 8 (if applicable) months
10 x 12
1. EDR anti-virus for DR servers (SOC monitored)
months
DR site network and security (firewall, micro-
segmentation, IDS/IPS, internet breakout –
1. 12 months
minimum 5 Mbps or bidder-recommended
bandwidth)
IT Service Continuity Management – 12 months
1. 12 months
(including 2 DR tests)
Replication link(s) between IDT primary hosting
environment (Telkom Hub Data Centre, Centurion)
1. 1
and the proposed DR environment – once-off
installation
Replication link(s) – monthly recurring cost (link
1. type, bandwidth, redundancy and carrier to be 12 months
specified)
Managed services, 24/7 monitoring and monthly
1. 12 months
reporting
Additional internet bandwidth during DR invocation
1. – rate per additional 10 Mbps per month (for one 1 month
month of invocation)
DR invocation fees and running costs while
1. operating from the DR site, if any (enter R0.00 if 1
none) – for one (1) invocation
1. TOTAL (12 months, excl. VAT) R
2. VAT where applicable @ 15% R
3. TOTAL COST R
7

1. MANDATORY QUALIFYING CRITERIA
Bidders must submit the following with their response. Failure to submit any of the following will
result in disqualification:
Ref Mandatory Evidence Required Submitted Bidder
Criterion (Yes / No) Proposal
Ref / Page
6.1 (M) DR data centre Proof that the DR data centre(s) are
location and located in South Africa, at least
information twenty (20) km from the Telkom Hub
security Data Centre, 61 Oak Avenue,
Highveld, Centurion (physical
address and distance to be stated),
together with a valid ISO/IEC
27001:2022 certificate, issued by an
accredited certification body, whose
scope covers the proposed DR
hosting facility and the hosting /
DRaaS services offered to IDT. The
certificate must identify the certified
organisation, service scope and
hosting location.
6.2 (M) Data centre Proof that the proposed DR hosting
resilience facility provides infrastructure
(minimum Tier III resilience equivalent to a minimum
or equivalent) Tier III data centre, by way of either:
(i) a valid Uptime Institute Tier III (or
higher) Constructed Facility
certification; or (ii) independently
verified evidence of equivalent
infrastructure resilience, including
concurrent maintainability, redundant
power and cooling systems, and
documented maintenance and
operational controls. Tier certification
of design documents only will not on
its own be accepted as proof of a
constructed facility.
6.3 (M) DR technology Proof of current partnership,
vendor accreditation or technical certification
certification with the manufacturer of the
proposed replication / DR
technology.
6.4 (M) Technical Completed Technical Compliance
Compliance Schedule (Section 3), with a
Schedule "Comply" response to all
requirements marked (M).
Certificate verification: All certificates submitted under 6.1 to 6.3 must be valid at the RFQ closing
date and verifiable with the issuing certification body. Where the bidder uses a third-party data centre
facility, the bidder must submit the facility operator’s relevant certificates together with proof of the
bidder’s contractual right to provide the proposed services from that facility. Certificates relating only
to the bidder’s head office or to a facility other than the proposed DR site will not be accepted.
Desirable certifications (not disqualifying): Bidders should also submit evidence of any of the
following certifications held for the proposed DR facility or services: ISO 22301 (Business Continuity
Management), ISO/IEC 27017 (cloud security controls), ISO/IEC 27018 (protection of personal
information in public cloud) and ISO/IEC 20000-1 (IT Service Management). These certifications will
not constitute grounds for disqualification.
8

D escription of item Qty
Once-off implementation and onboarding (design, configuration, initial full synchronisation, 1
commissioning DR test, documentation)
DR compute – reserved capacity for 10 servers (148 vCPU / 360 GB RAM) 12 Months
DR replicated storage – 36 060 GB (equal or better performance than primary) 12 Months
Replication / DR software licensing (per server) 10 X 12
Months
Microsoft Windows Server licensing for DR servers 10 X 12
Months
Microsoft SQL Server licensing for DR instances – Servers 1, 7 and 8 (if applicable) 3 X 12
Months
EDR anti-virus for DR servers (SOC monitored) 10 x 12
Months
DR site network and security (firewall, micro-segmentation, IDS/IPS, internet breakout – 12 Months
minimum 5 Mbps or bidder-recommended bandwidth)
IT Service Continuity Management – 12 months (including 2 DR tests) 12 Months
hosting environment (Telkom Hub Data Centre, Centurion) and the proposed DR 1
Replication link(s) – monthly recurring cost (link type, bandwidth, redundancy and carrier to 12 Months
be specified)
Managed services, 24/7 monitoring and monthly reporting 12 Months
Additional internet bandwidth during DR invocation – rate per additional 10 Mbps per month 1 Month
(for one month of invocation)
1
while operating from the DR site, if any (enter R0.00 if none) – for one (1) invocation
Service providers must quote the IDT a total price inclusive of VAT for the service that will be rendered, and
the quoted price must be valid for at least thirty (60) days after the closing date of this Request for Quotation.
• All SCM queries related to this RFQ must be submitted in writing to: Juniorm@idt.org.za
• All Technical related Queries must be directed in writing to: Molatelo.Makgatho@idt.org.za
NB: No query shall be allowed 12 hours prior to the closing date and time of this Request for quotation.
NB: The Independent Development Trust Reserve the right to withdraw or cancel this RFQ without
prior notification to the respondents
9

SBD 4
BIDDER’S DISCLOSURE
1. PURPOSE OF THE FORM
Any person (natural or juristic) may make an offer or offers in terms of this invitation to bid. In line
with the principles of transparency, accountability, impartiality, and ethics as enshrined in the
Constitution of the Republic of South Africa and further expressed in various pieces of legislation,
it is required for the bidder to make this declaration in respect of the details required hereunder.
Where a person/s are listed in the Register for Tender Defaulters and / or the List of Restricted
Suppliers, that person will automatically be disqualified from the bid process.
1. Bidder’s declaration
2.1 Is the bidder, or any of its directors / trustees / shareholders / members / partners or any
person having a controlling interest in the enterprise, employed by the state?
YES / NO
2.1.1 If so, furnish particulars of the names, individual identity numbers, and, if applicable, state
employee numbers of sole proprietor/ directors / trustees / shareholders / members/ partners or
any person having a controlling interest in the enterprise, in table below.
Full Name Identity Number Name of State institution
10

2.2 Do you, or any person connected with the bidder, have a relationship with any person who is
employed by the procuring institution? YES / NO
2.2.1 If so, furnish particulars:
……………………………………………………………………………………
……………………………………………………………………………………
2.3 Does the bidder or any of its directors / trustees / shareholders / members / partners or any
person having a controlling interest in the enterprise have any interest in any other related
enterprise whether or not they are bidding for this contract? YES / NO
2.3.1 If so, furnish particulars:
…………………………………………………………………………….
…………………………………………………………………………….
3 DECLARATION
I, the undersigned, (name)……………………………………………………………………. In
submitting the accompanying bid, do hereby make the following statements that I certify to be true
and complete in every respect:
3.1 I have read, and I understand the contents of this disclosure.
3.2 I understand that the accompanying bid will be disqualified if this disclosure is found not to
be true and complete in every respect.
3.3 The bidder has arrived at the accompanying bid independently from, and without
consultation, communication, agreement or arrangement with any competitor. However,
communication between partners in a joint venture or consortium will not be construed as collusive
bidding.
3.4 In addition, there have been no consultations, communications, agreements or
arrangements with any competitor regarding the quality, quantity, specifications, prices, including
methods, factors or formulas used to calculate prices, market allocation, the intention or decision
to submit or not to submit the bid, bidding with the intention not to win the bid and conditions or
delivery particulars of the products or services to which this bid invitation relates.
11

3.5 The terms of the accompanying bid have not been, and will not be, disclosed by the bidder,
directly or indirectly, to any competitor, prior to the date and time of the official bid opening or of
the awarding of the contract.
3.6 There have been no consultations, communications, agreements or arrangements made
by the bidder with any official of the procuring institution in relation to this procurement process
prior to and during the bidding process except to provide clarification on the bid submitted where
so required by the institution; and the bidder was not involved in the drafting of the specifications
or terms of reference for this bid.
3.7 I am aware that, in addition and without prejudice to any other remedy provided to combat
any restrictive practices related to bids and contracts, bids that are suspicious will be reported to
the Competition Commission for investigation and possible imposition of administrative penalties
in terms of section 59 of the Competition Act No 89 of 1998 and or may be reported to the National
Prosecuting Authority (NPA) for criminal investigation and or may be restricted from conducting
business with the public sector for a period not exceeding ten (10) years in terms of the Prevention
and Combating of Corrupt Activities Act No 12 of 2004 or any other applicable legislation.
I CERTIFY THAT THE INFORMATION FURNISHED IN PARAGRAPHS 1, 2 and 3 ABOVE IS
CORRECT.
I ACCEPT THAT THE STATE MAY REJECT THE BID OR ACT AGAINST ME IN TERMS OF
PARAGRAPH 6 OF PFMA SCM INSTRUCTION 03 OF 2021/22 ON PREVENTING AND
COMBATING ABUSE IN THE SUPPLY CHAIN MANAGEMENT SYSTEM SHOULD THIS
DECLARATION PROVE TO BE FALSE.
……………………………… ..……………………………………………
Signature Date
……………………………… ………………………………………………
Position Name of bidder
12

SBD 6.1
PREFERENCE POINTS CLAIM FORM IN TERMS OF THE PREFERENTIAL PROCUREMENT
REGULATIONS 2022
This preference form must form part of all tenders invited. It contains general information and
serves as a claim form for preference points for specific goals.
NB: BEFORE COMPLETING THIS FORM, TENDERERS MUST STUDY THE GENERAL
CONDITIONS, DEFINITIONS AND DIRECTIVES APPLICABLE IN RESPECT OF THE
TENDER AND PREFERENTIAL PROCUREMENT REGULATIONS, 2022
1. GENERAL CONDITIONS
1.1 The following preference point systems are applicable to invitations to tender:
- The 80/20 system for requirements with a Rand value of up to R50 000 000 (all
applicable taxes included); and
- The 90/10 system for requirements with a Rand value above R50 000 000 (all
applicable taxes included).
1.2 To be completed by the organ of state
The applicable preference point system for this tender is the 80/20 preference point
system.
a) 80/20 preference point system will be applicable in this tender. The lowest/ highest
acceptable tender will be used to determine the accurate system once tenders are
received.
1.3 Points for this tender (even in the case of a tender for income-generating contracts) shall
be awarded for:
(a) Price; and
(b) Specific Goals.
1.4 To be completed by the organ of state:
The maximum points for this tender are allocated as follows:
POINTS
PRICE 90 80
SPECIFIC GOALS 10 20
TARGETED GROUP
Women 3 6
Youth 3 6
People with Disabilities 2 4
Black People 2 4
Total points for Price and SPECIFIC GOALS 100 100
13

1.5 Failure on the part of a tenderer to submit proof or documentation required in terms of this
tender to claim points for specific goals with the tender, will be interpreted to mean that
preference points for specific goals are not claimed.
1.6 The organ of state reserves the right to require of a tenderer, either before a tender is
adjudicated or at any time subsequently, to substantiate any claim in regard to preferences,
in any manner required by the organ of state.
1. DEFINITIONS
(a) “tender” means a written offer in the form determined by an organ of state in response to
an invitation to provide goods or services through price quotations, competitive tendering
process or any other method envisaged in legislation;
(b) “price” means an amount of money tendered for goods or services, and includes
all applicable taxes less all unconditional discounts;
(c) “rand value” means the total estimated value of a contract in Rand, calculated at the time
of bid invitation, and includes all applicable taxes;
(d) “tender for income-generating contracts” means a written offer in the form determined
by an organ of state in response to an invitation for the origination of income-generating
contracts through any method envisaged in legislation that will result in a legal agreement
between the organ of state and a third party that produces revenue for the organ of state,
and includes, but is not limited to, leasing and disposal of assets and concession contracts,
excluding direct sales and disposal of assets through public auctions; and
(e) “the Act” means the Preferential Procurement Policy Framework Act, 2000 (Act No. 5 of
2000).
1. FORMULAE FOR PROCUREMENT OF GOODS AND SERVICES
3.1. POINTS AWARDED FOR PRICE
3.1.1 THE 80/20 OR 90/10 PREFERENCE POINT SYSTEMS
A maximum of 80 or 90 points is allocated for price on the following basis:
80/20 or 90/10
𝑷𝒕−𝑷𝒎𝒊𝒏 𝑷𝒕−𝑷𝒎𝒊𝒏
𝑷𝒔= 𝟖𝟎(𝟏− ) Or 𝑷𝒔= 𝟗𝟎(𝟏− )
𝑷𝒎𝒊𝒏 𝑷𝒎𝒊𝒏
Where
Ps = Points scored for price of tender under consideration
Pt = Price of tender under consideration
Pmin = Price of lowest acceptable tender
3.2. FORMULAE FOR DISPOSAL OR LEASING OF STATE ASSETS AND INCOME
GENERATING PROCUREMENT
3.2.1. POINTS AWARDED FOR PRICE
A maximum of 80 or 90 points is allocated for price on the following basis:
80/20 or 90/10
𝑷𝒕−𝑷𝒎𝒂𝒙 𝑷𝒕−𝑷𝒎𝒂𝒙
𝑷𝒔= 𝟖𝟎(𝟏+ ) Or 𝑷𝒔= 𝟗𝟎(𝟏+ )
𝑷𝒎𝒂𝒙 𝑷𝒎𝒂𝒙
14

Where
Ps = Points scored for price of tender under consideration
Pt = Price of tender under consideration
Pmax = Price of highest acceptable tender
1. POINTS AWARDED FOR SPECIFIC GOALS
4.1. In terms of Regulation 4(2); 5(2); 6(2) and 7(2) of the Preferential Procurement Regulations,
preference points must be awarded for specific goals stated in the tender. For the purposes
of this tender the tenderer will be allocated points based on the goals stated in table 1
below as may be supported by proof/ documentation stated in the conditions of this tender:
4.2. In cases where organs of state intend to use Regulation 3(2) of the Regulations, which
states that, if it is unclear whether the 80/20 or 90/10 preference point system applies, an
organ of state must, in the tender documents, stipulate in the case of—
(a) An invitation for tender for income-generating contracts, that either the 80/20 or
90/10 preference point system will apply and that the highest acceptable tender
will be used to determine the applicable preference point system; or
(b) Any other invitation for tender, that either the 80/20 or 90/10 preference point
system will apply and that the lowest acceptable tender will be used to determine
the applicable preference point system,
Then the organ of state must indicate the points allocated for specific goals for both the
90/10 and 80/20 preference point system.
Table 1: Specific goals for the tender and points claimed are indicated per the table below.
(Note to organs of state: Where either the 90/10 or 80/20 preference point system is
applicable, corresponding points must also be indicated as such.
Note to tenderers: The tenderer must indicate how they claim points for each preference
point system.)
Number of Number of Number of Number of
points points points points
claimed claimed
Allocated Allocated
(80/20
(90/10
The specific goals (90/10 system) (80/20 system)
system)
allocated points in terms (To be system) (To be
of this tender (To be
completed by (To be completed by
completed by
the organ of completed by the tenderer)
the tenderer)
state) the organ of
state)
Women 3 6
Youth 3 6
People with Disabilities 2 4
Black People 2 4
15

DECLARATION WITH REGARD TO COMPANY/FIRM
4.3. Name of company/firm…………………………………………………………………….
4.4. Company registration number: …………………………………………………………...
4.5. TYPE OF COMPANY/ FIRM
 Partnership/Joint Venture / Consortium
 One-person business/sole propriety
 Close corporation
 Public Company
 Personal Liability Company
 (Pty) Limited
 Non-Profit Company
 State Owned Company
[TICK APPLICABLE BOX]
4.6. I, the undersigned, who is duly authorised to do so on behalf of the company/firm, certify
that the points claimed, based on the specific goals as advised in the tender, qualifies the
company/ firm for the preference(s) shown and I acknowledge that:
i) The information furnished is true and correct;
ii) The preference points claimed are in accordance with the General Conditions as
indicated in paragraph 1 of this form;
iii) In the event of a contract being awarded as a result of points claimed as shown in
paragraphs 1.4 and 4.2, the contractor may be required to furnish documentary proof
to the satisfaction of the organ of state that the claims are correct;
iv) If the specific goals have been claimed or obtained on a fraudulent basis or any of
the conditions of contract have not been fulfilled, the organ of state may, in addition
to any other remedy it may have –
(a) Disqualify the person from the tendering process;
(b) Recover costs, losses or damages it has incurred or suffered as a
result of that person’s conduct;
(c) Cancel the contract and claim any damages which it has suffered as
a result of having to make less favourable arrangements due to such
cancellation;
(d) Recommend that the tenderer or contractor, its shareholders and
directors, or only the shareholders and directors who acted on a
fraudulent basis, be restricted from obtaining business from any organ
of state for a period not exceeding 10 years, after the audi alteram
partem (hear the other side) rule has been applied; and
(e) Forward the matter for criminal prosecution, if deemed necessary.
……………………………………….
SIGNATURE(S) OF TENDERER(S)
SURNAME AND NAME: ……………………………………………………….
DATE: ………………………………………………………
ADDRESS: ………………………………………………………
………………………………………………………
………………………………………………………
………………………………………………………
16
