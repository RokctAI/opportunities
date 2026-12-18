SAP HANA Migration Question and Answers
Question Response
Are you looking to remain On-Prem or is cloud an Please refer to Section 4 (pg. 20) defining the
option? strategic objectives and scope.
Are you moving from PI/PO to integration suite as Yes – This is a separate project currently in
well? progress.
Is that project already being implemented or are Integration Suite Project will start before the
you planning on doing it after this project? SAP S/4HANA migration project. As part of the
S/4HANA planning, key dependencies will need
to be addressed.
Is it mandatory for the South African JV partner to Any of the partners may provide the
hold SAP Sell Authorization, or can the accreditation in a JV. Not in subcontracting.
international JV partner's SAP authorization satisfy
this requirement
Do you know how many custom objects you have Number of Custom Objects = 3, 712, 871
in your ECC system already?
Can the international JV partner provide the Yes. In a JV, any documentation may be
mandatory SAP Gold Partner accreditation, SAP provided by any of the partners.
S/4HANA PCE authorization, SuccessFactors
authorization and RISE with SAP competency?
Will RAF accept SAP S/4HANA migration and Yes. However, the reference letters must align
SuccessFactors implementation references to the requirements, and the references must be
completed outside South Africa by the international contactable.
JV partner?
There is mention of BW on the document but no SAP BW is out of scope – will embedded
mention of its status, is it part of the upgrade to version
BW4HANA or has it been upgraded already, or is

RAF intending to use the Embedded version within
S4?
Could you please advise if there is any possibility No. Due to the business criticality of the project,
to relax the SAP PartnerEdge Gold status RAF will not revise the requirement.
requirement to allow qualified Exempted Micro
Enterprises to participate in the tender?
Has RAF already procured the SAP S/4HANA SAP Licenses will be procured by RAF. Bidder
Private Cloud Edition (RISE with SAP) must not include SAP licenses in their proposal.
subscriptions directly from SAP, or must bidders
include these subscriptions in their commercial
proposal?
Has RAF already procured SAP SuccessFactors Licenses for SFSF Employee Central, Learning
licences for the modules included in the scope, or and Compensation modules will be procured
are bidders expected to supply these licences? separately.
Recruitment and Performance & Goals modules
have already been procured.
Is there a possibility of extension for responses to Due to the criticality and the timelines, an
15 Dec? extension will not be considered.
May we please be supplied with Bill of Materials for This information will be supplied to the
the S4/HANA licenses, if possible. successful bidder.
6.1 says the 18-month window includes 90-day Please refer to section 6.1
Hypercare and 90-day Managed Support.
7.2.1 scores shorter plans higher. For criterion
7.2.1, does the scored delivery period include the
90-day Hypercare and 90-day Managed Support &
Handover periods, or only implementation up to
go-live for phase 1?

Section 7.2 states a minimum functional threshold The threshold is 70
of 75 points, while the description of Phase 3 of the
evaluation process refers to 70 points.
Please confirm which threshold applies.
Has the RAF already contracted SAP S/4HANA RISE with SAP contract started in February
Cloud Private Edition through RISE with SAP? 2024
If so, please confirm the SAP S/4HANA release,
the number and size of tenants, the SAP data
Tenant
Description Size
centre region, the SAP Enterprise Cloud Services
Type
included and the contract start date.
If not, should bidders include the RISE with SAP RISE with 200 Full Use
subscription in the pricing schedule? SAP Equivalents
Production S/4HANA (FUEs); 7 × 256
Cloud, private GB memory
edition extension
RISE with
SAP 7 × 256 GB
Non-
S/4HANA memory
Production
Cloud, private extension
edition
SAP DSEE
Document Cloud, private
1 Tenant
Storage edition (8
cores)
SAP Content
Content Server Cloud,
1 Tenant
Server private edition
(S)
Objective 7 provides for the SAP HCM solution and SAP Payroll will remain on SAP S/4HANA –
data to be migrated to SAP SuccessFactors, while which will be on HANA 2025 – Payroll will not be
the Phase 1 scope summary provides for migrated to SuccessFactors

Employee Central to be integrated with SAP
S/4HANA HCM.
Please confirm the target platform for South
African payroll and time management: SAP HCM
for SAP S/4HANA (integrated with Employee
Central), SAP SuccessFactors Employee Central
Payroll, or another option.
Does the RAF hold the required subscription or The RAF will procure the required subscription
licence, and how many employees and payroll licenses for SuccessFactors. All other licenses
areas are processed? for S/4HANA will be converted to FUE’s. Current
headcount is ±3200 employees.
Please also confirm whether SAP HCM in No. There is no provision or requirement for
compatibility mode is expected to be used after the H4S4.
conversion, given that its usage rights end on 31
December 2030, and the number of parallel payroll
runs expected before go-live.
Please provide the latest SAP Readiness Check, The successful bidder will be expected to re-run
Simplification Item Check or ABAP Test Cockpit the Readiness Check and related analysis
results or, if these are not available, the number of activities.
active custom objects (programs, enhancements,
forms, workflows and reports) and modifications to Number of active custom objects = 3,712,871
SAP standard.
Please confirm the expected duration and start of The full scope of Phase 2 is not known or
Phase 2, its pricing basis, and the expected scoped but estimated to be 6 – 12 months.
volumes (for example, the number of processes to Proposals can be capacity/resource-based
be automated, workflows, SAP Fiori roles and SAP models over the period – e.g. bucket of hours
Business Integrity Screening scenarios). concept.
Please also confirm whether the 18-month Refer to section 6.1.
implementation limit, and the project plan scoring
under criterion 7.2.1, apply to Phase 1 only.

Objective 2 requires zero service disruption to the Cutover can be planned for non-business hours
organisation. – e.g. over a weekend (Fri – Sun)
Please confirm the maximum acceptable business
downtime for the production cutover, and any
blackout periods (for example month-end, year-
end, payroll runs and claims processing peaks).
Please provide the SAP system landscape Tier environment (Dev/QA/PRD)
(systems, clients and transport routes), the DB Size 2.6TB
database size and growth rate, and the number of Growth Rate 10GB per year
named and concurrent users by module.
Requirement P1R06 provides for existing SAP BW BW is out of scope and will not be
reports to be standardised and for CDS views to be converted/migrated to BW/4HANA .
developed.
How many SAP BW reports, queries and
InfoProviders are in use, and is the SAP BW
system itself to be converted (for example to SAP
BW/4HANA), retained or retired?
Which integration middleware is currently in use? All integrations to be migrated to SAP
Please provide an interface inventory, including the Integration Suite.
Guidewire, banking, IAM, PAM and SIEM
interfaces, with direction, technology and Detailed information will be provided at the
frequency. Please also confirm which identity project initiation with successful bidder.
provider is used (for example Microsoft Entra ID),
and whether SAP Cloud Identity Services is Microsoft Entra is the current and preferred
already in use. identity provider.
Please confirm the current SAP GRC release and Yes, SAP GRC is licensed - GRC V12
components in use, the intended meaning of “SAP Only Access Control is in use.
S/4HANA Embedded GRC”, and whether SAP
GRC Process Control is currently licensed.

Please also confirm how many years of GRC audit- 5 – 10 years history, customizable based on
log history must be retained, and whether changing business requirements.
segregation-of-duties checks must also cover SAP
SuccessFactors and SAP BTP. SuccessFactors must be integrated into GRC.
Will the RAF accept the retirement of the SAP Yes.
Enterprise Portal, with employee and manager
self-service moving to SAP SuccessFactors and
the SAP Fiori launchpad, as a compliant response
to the portal requirement?
Please confirm which of the following the RAF Procurement of SuccessFactors Employee
already holds and which bidders must price: SAP Central, Learning, and Compensation is in
Cloud ALM, Joule, WalkMe, SAP Business progress.
Integrity Screening, SAP SuccessFactors Current entitlements include Cloud ALM,
Employee Central, Learning and Compensation, Integration Suite, SAP BTP.
SAP Integration Suite, SAP Build Process
Automation or other SAP BTP services, and testing Testing tooling and requirements are covered in
tools such as Tricentis. section 4.8.
How many years of HCM history must be migrated No existing archiving strategies in place. Refer
to SAP SuccessFactors, and what data retention to Section 4.4.3 for requirements.
and archiving policies apply to SAP ECC data
before decommissioning?
Please also confirm how long SAP ECC must ECC must remain in read-only mode until
remain available in read-only mode after go-live, migration is fully signed-off. (Estimate
and whether decommissioning includes the on- ±3months).
premise infrastructure and the Oracle database
licences.
Will changes to the Master Deliverable List after Yes. Changes to contracted scope to be
award be managed through a change control managed formally via CRs.
process where they affect effort, cost or schedule?
Section 4 refers to “System Upgrade” but does not Refer to Section 4 (pg 21 and pg 22)
define it. Please provide the definition and confirm
how it differs from “System Conversion”.

SAP Fiori appears as a Phase 1 requirement Phase 2 requirements focus on further business
(P1R09) and as “Deployment of Role-Based SAP optimization and automations. Apps
Fiori UX Applications” in Phase 2. developed/deployed in this phase enhance or
Please confirm the SAP Fiori scope expected in automate existing processes.
each phase, and the number of business roles in
scope.
Objective 4 refers to Joule and WalkMe, but only WalkMe is referenced in Section 4 (Objective 4)
the activation of Joule is assigned to a phase as an example of SAP's digital adoption and
(Phase 2). Please confirm whether WalkMe is in customer experience capabilities ("such as
scope and, if so, in which phase and for which Joule and WalkMe") intended to enhance user
applications and user groups. experience and adoption. While SAP Joule is
explicitly mandated as a deliverable in Phase 2,
WalkMe is not mandated as a standalone
deliverable in Phase 1 or Phase 2 unless
determined to be required during the Business
Analysis and Process Redesign activities
(Section 7.4) or subject to the RAF's SAP
licensing entitlements
Requirement P1R02 makes Employee Central a Yes
key dependency for the SAP S/4HANA migration.
Will the RAF accept Employee Central going live
first, integrated with the current SAP ECC HCM
system, followed by the SAP S/4HANA
conversion?
Are there periods (for example tax year-end or Yes. Fiscal year end (March-April) must be
salary review cycles) during which Employee avoided
Central may not go live?
For requirement P1R01, please provide the current This information will be provided at the
SAP contract, licence and subscription schedules. appropriate time. Bidder must ensure they have
Please also confirm whether the deliverable will be the expertise to deliver this requirement.
accepted on delivery of the documented
recommendations, given that changes to licence Deliverable must include consultation with SAP.
consumption also require SAP's approval.

The RFB requires the latest stable release of SAP Yes, SAP S/4HANA Cloud Private Edition (PCE)
S/4HANA Cloud Private Edition. Please confirm 2025 is confirmed as the baseline target
whether the target is SAP S/4HANA 2025 and release, representing the latest stable release
which Feature Package Stack (FPS) applies, for available at the time of bid publication.
example FPS02 or FPS03 (planned for March
2027). Once the target release and Feature Package
Stack are formally baselined during the Project
If SAP releases a newer version before go-live, are Initiation and Planning Phase any subsequent
bidders expected to target it? SAP major release or FPS upgrade introduced
mid-project will be evaluated on a risk, timeline,
and stability basis. Upgrades to a newer version
would only be pursued if it can be
accommodated without jeopardizing Go-Live
stability or the 18-month timeline and would be
governed through the formal RAF project
change control process.
Please confirm the production go-live date that the Refer to section 3.
RAF requires and the business drivers for that
date.
Please also confirm whether the RAF has
committed to SAP extended maintenance for SAP
ECC 6.0, given that mainstream maintenance
ends on 31 December 2027.
Please confirm whether the required outcome is a Refer to section 3. Explanations of Phase 1 vs
like-for-like technical conversion or whether it Phase 2.
includes selective process redesign.
Please also confirm which outcomes are
mandatory at go-live and which may be deferred,
and how many custom solutions the RAF expects
to replace with standard SAP S/4HANA
functionality.
Does the RAF's RISE with SAP contract include As noted in Section 4.4.2, the target
SAP Enterprise Cloud Services (ECS) migration environment operates under the RISE with SAP

services, or must the bidder perform and price the shared responsibility model, where SAP
technical migration? Please provide the applicable Enterprise Cloud Services (ECS) manages the
RISE with SAP roles and responsibilities underlying cloud infrastructure and standard
document. managed cloud operations as defined in SAP's
standard RISE with SAP Private Cloud Edition
(PCE) Roles and Responsibilities matrix.
Bidders must price and execute all partner-side
technical migration, Basis conversion,
functional configuration, integration, security
hardening, and application-level responsibilities
required to transition the RAF from on-premises
SAP ECC 6.0 EHP8 to SAP S/4HANA PCE. The
RAF's specific ECS tenancy details and detailed
RACI alignment with SAP ECS will be finalized
with the appointed service provider during the
Project Initiation and Planning Phase
Please confirm the status of the Business Partner Information will be provided at project initiation.
(customer-vendor integration) conversion and the
finance pre-conversion checks, and the number of
company codes and controlling areas in scope.
Please also confirm whether claimants or
employees are maintained as vendors, and
whether Funds Management or Public Sector
Management is in use.
Please confirm which target environments are Development, QA, Production, DR.
required (sandbox, development, quality
assurance, pre-production, training and disaster Copies/extracts from the existing production
recovery), and whether a copy of production can environment for conversion, testing, and
be made available for conversion rehearsals. rehearsals will be governed by RAF's
environment refresh, access control, and data
protection/POPIA policies—including
mandatory data masking/anonymization (e.g.,
via SAP TDMS or an equivalent approved
process) when copying sensitive production

data into non-production environments such as
Development or QA. Specific landscape refresh
schedules and rehearsal data-copy procedures
will be agreed upon during project initiation and
cutover planning.
Requirements P1R16 and P1R17 provide for three Refer to Section 6.1, and the relevant sections
months of hypercare followed by three months of defining the deliverables of each item (4.17 &
managed support and handover to the incumbent 4.18).
SAP Support and Maintenance provider.
Please follow pricing guidelines.
Please confirm: Where bidders wish to demonstrate further
(a) whether these six months count towards the 18- breakdown on pricing, please ensure it is done
month implementation limit and the plan duration separately in addition to the template/guidelines
scored under criterion 7.2.1, or are measured from provided.
go-live and excluded from the plan score;
(b) the scope, support hours and service levels
expected during each period, including whether
managed support covers incident resolution or
only knowledge transfer and handover;
(c) the identity of the incumbent provider, and
whether the RAF will require it to take part in the
handover;
(d) whether these periods should be priced
separately in the pricing schedule (SBD 3.1); and
(e) the exit criteria for hypercare.
Please also provide, if available, SAP support
ticket volumes for the past 12 months by module
and priority.
Requirement P1R05 includes benefits Not in scope.
management and benefit tracking under SAP
SuccessFactors Compensation.
As SAP SuccessFactors Compensation covers
salary planning and incentive management, please
confirm whether SAP SuccessFactors Employee

Central Global Benefits is in scope, or whether
employee benefits are administered in payroll. If
benefits administration is in scope, please confirm
the number of benefit plans and employees
covered.
Requirement P1R06 provides for optimised CDS The reference to CDS views in Requirement
views on SAP S/4HANA and SAP SuccessFactors. P1R06 (Section 4.1.1) applies specifically to the
SAP S/4HANA database layer, where annotated
As CDS views apply to SAP S/4HANA and SAP CDS views must be built and exposed for
SuccessFactors reporting is delivered through incremental/delta external extraction via
People Analytics, please confirm the intended standard APIs (e.g., REST over HTTPS) or ETL
reporting approach for SAP SuccessFactors and workloads.
the number of HR reports and dashboards For SAP SuccessFactors (Employee Central,
required. Learning, and Compensation), reporting and
analytics must leverage standard native
SuccessFactors reporting capabilities
For requirement P1R18, please confirm the The RFB does not prescribe fixed baseline
expected duration of benefits realisation and numbers upfront. The appointed service
performance support, the measures (KPIs) and provider is required to apply recognized benefits
baseline to be used, and who will own and provide realisation frameworks and techniques in
the baseline data. collaboration with internal RAF stakeholders to
formally define the specific KPIs, metrics, and
baseline measurements during the Project
Initiation and Planning Phase (Section 6.5).
These KPIs must align with the RAF
Organisational Strategy and cover the core
benefit dimensions specified in Section 4,
including operational process efficiency,
reduced maintenance and licensing costs
(TCO), system resilience/performance,
improved user experience and adoption, and
data-driven reporting insights, etc
Please confirm the number of end users and key All 3200 staff will require training, appropriately
users to be trained, whether a train-the-trainer or tailored based on user proficiency, function and
end-user training approach is expected, the experience.
preferred delivery mode (classroom or online), and

whether training is required at RAF regional
offices.
Please confirm the acceptance criteria and review To be defined and formalised during
period that will apply to each deliverable, whether contracting.
a deliverable will be deemed accepted if the RAF
does not respond within the review period, and
how deliverable acceptance will be linked to
payment.
SBD 3.1 requires firm prices over a contract term Please supply all pricing in local currency.
of up to two years.
Please confirm whether SAP and third-party costs
priced in foreign currency may include an
exchange rate adjustment mechanism, and
whether price escalation will apply to Phase 2
services delivered in the second year.
Please provide a list of the third-party add-ons, To be provided on project initiation.
archiving tools and output management products
installed on SAP ECC, and confirm who holds the
vendor relationships and licences for these
products.
Please confirm whether the RAF is bound by a Yes. All National regulatory policies and
government or internal data-residency or cloud frameworks must be considered.
policy (for example the National Data and Cloud
Policy, the Minimum Information Security
Standards or a board-approved cloud policy), and
which data classifications may be hosted in SAP
S/4HANA Cloud Private Edition and SAP
SuccessFactors.
Please confirm whether SAP BTP services (such Refer to the National Data and Cloud Policy.
as SAP Integration Suite, SAP Cloud Identity
Services and SAP Build Work Zone), SAP Cloud
ALM, Joule and WalkMe must be hosted in, and
process data in, South Africa, and whether
backups, disaster recovery copies and log
archives must also remain in South Africa.

Please confirm the recovery time and recovery Active-Passive
point objectives (RTO and RPO) that apply to each
critical service, whether disaster recovery must be
provided in SAP S/4HANA Cloud Private Edition
and, if so, in which mode (active-active, active-
passive or manual recovery), any backup retention
required beyond the standard SAP Enterprise
Cloud Services, and whether disaster recovery
must use a secondary SAP data centre region
within South Africa.
Please describe how Guidewire claim payments To be provided with appointed service provider
flow into SAP payment runs, bank files and at project initiation.
reconciliation, the volumes and timing involved,
and the maximum acceptable interruption to claim
payments during the production cutover.
Please confirm whether SAP Enterprise Cloud External staff can access environments via VPN
Services, SAP Support, bidder or subcontractor or VDI solutions.
staff located outside South Africa may access
production systems or personal data and, if so,
which controls apply (for example approval,
session recording and data-access restrictions).
Please confirm who will hold go/no-go and rollback To be formalized at project initiation phase
authority for each production cutover (SAP
SuccessFactors Employee Central and SAP
S/4HANA), and the change-freeze rules that will
apply to SAP ECC development and transports
during the conversion.
Please confirm whether recognised trade unions or Relevant RAF stakeholders will manage any
the relevant bargaining council must be consulted and all such engagements.
before changes to HR, payroll or employee self-
service processes, and the notice periods that
apply.
Please confirm whether personal data must be Yes. In accordance with Section 4.11.4
blocked or deleted at the end of its retention period (Requirement P1R10), the solution must
in SAP S/4HANA and SAP SuccessFactors (for comply with POPIA and GDPR mandates,
example using SAP Information Lifecycle including the implementation of purpose-bound

Management), whether Read Access Logging is processing, data masking, and "right to be
required for sensitive data, and which National forgotten" workflows (blocking and
Archives and Records Service disposal authorities deletion/destruction upon expiry of retention
apply. periods) within the SAP S/4HANA core and SAP
SuccessFactors, aligned with the RAF's data
lifecycle and retention policies. Standard SAP
Information Lifecycle Management and SAP
SuccessFactors Data Retention Time
Management capabilities should be leveraged
to enforce end-of-purpose blocking and deletion
rules in line with the RAF's contracted SAP
licensing entitlements
Please confirm which SAP Solution Manager 7.2 Functionalities in use:
functions are currently in use (for example Change • System monitoring
Request Management, test • EWA
management, process documentation and • Focus insights
monitoring), so that the scope of the transition to
SAP Cloud ALM can be defined.
Please confirm the SAP Content Server version in Content Server 4.6
use, the document volumes and ArchiveLink
repositories, and the data that has already been
archived from the Oracle database.
Please confirm the SAP data centre in which the Frankfurt Germany
current SAP SuccessFactors instance is hosted
and the tenants in use (test and production), and ±5 Learning providers are planned to be
whether SAP SuccessFactors Employee Central, integrated.
Learning and Compensation will be implemented
in this instance.
Please also confirm how many Learning content
providers must be integrated, and whether the

existing Recruiting and Performance & Goals
integrations must be reconfigured.
Please confirm the network connectivity that Network and connectivity will be the
exists, or is planned, between the RAF and the responsibility of RAF
SAP data centre (for example a VPN or private
connection), and whether establishing this
connectivity is in the bidder's scope.
Please confirm who will be responsible for Refer to section 4.4.2 and 4.4.3
cleansing customer, vendor and HR data before
the conversion and the Employee Central
migration, and whether RAF process owners,
subject matter experts and user acceptance
testers will be available at defined times during the
project. Please also confirm whether bidder staff
must work on site, and whether security vetting of
bidder staff is required.
Please confirm the number of user acceptance In alignment with SAP Activate / Hybrid
testing cycles expected, the transaction volumes to methodology, bidders must plan and price for
be used for performance and load testing, and comprehensive RAF-led UAT support sufficient
whether independent third-party penetration to achieve formal business sign-off across all in-
testing is in the bidder's scope in addition to the scope processes, integrations, reporting, and
security testing required under P1R07. Please also access controls—typically comprising at least
confirm whether copies of production data may be one full UAT cycle (plus regression/re-testing of
used for testing once the bidder has scrambled resolved defects).
them in line with POPIA.
Where the bidder is a joint venture or consortium, Any of the partners in the JV can hold the
please confirm whether each member must hold required accreditation. A combined certificate is
SAP PartnerEdge Gold (or higher) status, both only the BBBEE and both/more partners should
service authorisations and the RISE with SAP declare separately on SBD 4.
competency at Advanced or Expert level, or
whether the members may meet these
requirements together. Please also confirm
whether the certificates must be issued in the
name of the joint venture or of each member.

Please confirm whether CVs of subcontractor staff, If subcontracting is done, only documents of the
submitted on the Annexure A template, will be Main (Primary) contractor should be used. No
scored under the key personnel criteria, and documentation of subcontractor will be used to
whether references for projects delivered by a qualify/advance a bidder.
subcontractor will count under criterion 7.2.2.
Please also confirm whether subcontractor staff
must be named in the bid, and whether replacing a
named resource after award requires the RAF's
approval.
Please confirm whether there is a limit on the share The share between the Main/Primary contractor
of the contract value or work that may be and the subcontractor will be guided by the
subcontracted, or any requirement to subcontract subcontractor agreement that should be
to designated groups. Please also confirm whether enclosed in the proposal
SBD 6.1 requires a subcontracting declaration,
and whether a subcontractor's status will be taken
into account when specific goals points are
awarded.
Please confirm whether each subcontractor must All bidders including subcontractors must be
submit its own tax compliance PIN and CSD registered with CSD and tax matters will be
registration number with the bid, and whether verified through CSD, and all bidders must
subcontractors must hold their own professional comply with POPIA before award.
indemnity cover with the privacy breach and cyber
extension. Please also confirm whether POPIA
operator agreements with subcontractors must be
in place before award.
Please provide the complete current SAP To be formalized at project initiation
landscape, including SID/system, SAP
product/version, DB/version, environment count
and size, HA/DR setup, and DEV/QA/PRD
topology for ECC, BW, GRC, Solution Manager,

Enterprise Portal, Content Server and other
connected SAP applications.
Please provide current custom development To be formalized at project initiation
volumes, including Z programs/objects,
enhancements, forms, workflows, interfaces,
custom tables and modifications, together with
available usage statistics.
Please share the latest SAP Readiness Check, To be formalized at project initiation
Simplification Item Check, ATC/custom-code
analysis, HANA sizing/EWA reports and
CVI/Business Partner readiness results, if
available.
Please provide the complete interface inventory, To be formalized at project initiation
including source/target system,
technology/middleware, direction, frequency,
volumes and criticality, particularly integrations
with banking, Guidewire, IAM, PAM, SIEM and
other external systems.
Please provide current database size and growth, See above.
data volumes by key functional area, historical
data retention requirements, existing archiving
objects/policies and the expected volume/history
to be retained in S/4HANA versus archived.
Please confirm the complete functional scope Phase 1 must ensure full parity of functionality
currently active in ECC. The RFB specifically in ECC. Refer to section 4 in specifications.
identifies FI/CO, MM and Payroll, while testing
references SCM and other areas. Please identify
all active modules/submodules and whether each
is expected to remain functionally equivalent in
Phase 1.
Please provide the employee/user population for To be provided at project initiation
SuccessFactors Employee Central, Learning and
Compensation, including employee types,
organisational/legal entities, locations and payroll
populations.

Please provide the current and target To be provided at project initiation
SuccessFactors/HR third-party integration
inventory, including payroll, medical aid,
pension/retirement, benefits, learning content
providers and other HR platforms.
Please clarify the target HCM/payroll architecture. Correct.
Will Employee Central become the HR system of
record while payroll remains on SAP S/4HANA All ECC capabilities must be decommissioned
HCM/Payroll, and which existing ECC HCM post migration.
capabilities are expected to be decommissioned
versus retained?
Please provide the existing SAP BW landscape BW is not in scope
and reporting inventory, including number of BW
reports/query objects, data sources/extractors,
custom objects, data volumes and consuming
applications.
Please provide the current number of SAP GUI To be provided at project initiation
transactions/user roles, active user population and
any preliminary list of SAP Fiori apps/personas
expected to be implemented in Phase 1.
Please provide the current GRC landscape and Sensitive information - To be provided at
volumes, including GRC version, Access project initiation
Control/Process Control components in use,
number of roles/users, SoD rules, ARM workflows,
Firefighter IDs and integrations.
Please quantify the current reports, forms, To be provided at project initiation
workflows, batch jobs and Fiori/GUI transactions
requiring remediation, redesign or regression
testing.
Please confirm which testing and test- Refer to section 4.8
management tools/licenses RAF currently owns
and will make available, including Tricentis or
equivalent, and provide current automated
regression coverage, if any.
Please confirm the RAF/business responsibilities To be provided at project initiation
for UAT execution and sign-off, including expected

number of business testers and whether the bidder
is responsible only for enablement/support or also
test execution.
The RFB references SAP TDMS “or a No, bidder to propose recommended tool
tool/process” for non-production data masking.
Please confirm whether RAF has an existing
masking/tool licence and whether tool
licensing/subscription costs should be included
within the bidder's fixed price.
Please clarify the expected IFRS 17 scope: is the Bidder must ensure IFRS 17 compliance is
requirement limited to S/4HANA maintained post migration.
readiness/integration/reporting enablement, or
does RAF expect implementation/configuration of
IFRS 17 capabilities as part of this engagement?
Please also identify existing actuarial/IFRS 17
applications and interfaces.
Please provide the current SAP Addressed earlier in this document.
licensing/subscription inventory and confirm which
SAP subscriptions are already procured or
planned by RAF for S/4HANA PCE/RISE, BTP,
Integration Suite, Cloud ALM, SuccessFactors,
Joule, WalkMe and BIS.
Please quantify the anticipated Phase 2 scope, Addressed earlier in this document.
including processes targeted for BPR/automation,
number of workflows/use cases, Fiori applications
and SAP Business Integrity Screening detection
scenarios.
Please confirm whether identification of additional Addressed earlier in this document
opportunities during business analysis
automatically creates fixed-price implementation
scope, and if so, what agreed baseline, materiality
threshold and change-control mechanism will
govern such additions.
Section 6.1 mandates completion within 18 months Addressed earlier in this document
including 90-day Hypercare and subsequent 90-
day Operational Support, whereas the evaluation

awards maximum implementation-plan points for
delivery within 12 months. Please confirm whether
the scored duration includes both 90-day support
periods or refers only to implementation/go-live.
Please confirm whether the 18-month mandatory Correct, 18-month window applied to Phase 1.
timeline includes both Phase 1 and Phase 2, or
whether the 18-month requirement applies
principally to Phase 1 conversion/SF
implementation with Phase 2 completed within the
overall two-year appointment period.
Please confirm which Annexure A roles must be All roles in Annexure A can be requested to be
physically based in South Africa for the entire on site for part of or the entire duration of the
engagement, versus merely being available to project.
work onsite when requested, and provide the
expected onsite frequency/location.
Please define the expected on-site SME RAF expects the bidder to propose based on
composition and coverage during the 90-day their experience.
Hypercare period, including roles, working hours,
weekends/public holidays and 24x7/on-call
expectations.
Please confirm whether the stated 2/4/8/24-hour SLAs refer to service recovery/restoration.
SLAs represent resolution times or
restoration/workaround targets, and clarify service
hours, measurement clock, SLA exclusions and
applicable service credits/penalties.
Please confirm whether the bidder's fixed price Bidders proposal must not include any SAP
should include SAP/OEM subscriptions, BTP related licensing or subscription.
consumption, third-party products/testing tools,
travel, accommodation, training infrastructure and
hypercare/support tooling, or whether any of these
will be RAF-provided
Please provide the intended payment/milestone To be provided at contracting stage
schedule and deliverable acceptance criteria,
particularly because the bid requires firm ZAR
pricing.

Please specify the required performance-security The performance security will be addressed in
percentage/amount, as GCC 7 refers to an amount the SLA with the awarded bidder.
to be defined in the SCC, but the amount is not
apparent in the bid specification.
Please confirm the applicable technical threshold. The applicable threshold is 70 out of 100
Section 7.2 states 75/100, whereas the later points.
scoring table/NB states 70/100.
Please confirm the official bid closing date. The Updated accordingly.
cover and instructions state 04 December 2026,
while Part A displays 04 November 2026.
Please provide the employee population, legal To be provided at project initiation
entities, organisational units/locations and user
populations applicable to Employee Central,
Learning and Compensation, including employee
categories and payroll population.
Please provide the number and details of To be provided at project initiation
HR/SuccessFactors integrations, including payroll,
medical aid, pension/retirement, benefit providers
and other downstream/upstream applications.
The pricing instructions state that outputs of Significant changes to the scope or deliverables
business analysis may impact scope and "all items will be managed via formal change control.
resulting from the business analysis will Where is commercial implication, such must be
automatically be in scope." Please clarify how such formally indicated.
additional scope will be governed commercially,
including baseline assumptions, materiality
thresholds and change-control mechanism.
