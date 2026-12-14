---
title: European Legal Resources and References
author:
  - name: Mario Locati
    orcid: https://orcid.org/0000-0003-2185-3267
---

(eu-legal-resources)=
# European Legal Resources and References

Research Data Management operates within an evolving European legal ecosystem that covers data protection, open data, intellectual property, cybersecurity, interoperability, artificial intelligence, and domain-specific data infrastructures. Below is a chronological reference list of key European Union regulations and directives relevant to drafting and implementing a Data Management Plan (DMP), followed by curated terminology resources.

:::{note}
**Note on EU legal acts:** **Regulations** are directly binding and applicable across all EU Member States, whereas **Directives** establish goals that Member States transpose into national legislation. Because legal texts are periodically amended, always consult the official EUR-Lex links below for consolidated versions and updates.
:::

## European Union Data-Related Legal Framework

1. **Directive 96/9/EC of the European Parliament and of the Council of 11 March 1996 on the legal protection of databases** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/1996/9/oj)

   This directive harmonises legal protection for electronic and non-electronic databases across the EU through a two-tier system: copyright protection for databases that represent an author's original intellectual creation in selecting or arranging content, and a *sui generis* right protecting makers who make a substantial investment in obtaining, verifying, or presenting database contents. In a DMP, it directly affects database ownership, extraction/re-utilisation rights, and open licensing choices (e.g., CC0 or CC BY 4.0).

2. **Directive 2003/4/EC of the European Parliament and of the Council of 28 January 2003 on public access to environmental information and repealing Council Directive 90/313/EEC** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2003/4/oj?locale=en)

   Aligning EU law with the Aarhus Convention, this directive guarantees the public's right to access environmental information held by or for public authorities without having to state an interest, and requires active, systematic electronic dissemination. It defines narrow grounds for refusing access—such as confidentiality or intellectual property—which must be interpreted restrictively. For researchers in environmental sciences at public institutions, it shapes openness obligations and exemptions in DMPs.

3. **Directive 2007/2/EC of the European Parliament and of the Council of 14 March 2007 establishing an Infrastructure for Spatial Information in the European Community (INSPIRE)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2007/2/oj?locale=en)

   INSPIRE establishes a pan-European infrastructure to make spatial data held by public authorities compatible and usable across borders in support of environmental policies. It mandates standardised metadata, harmonised data specifications across 34 spatial themes, network services (discovery, view, download, transformation), and clear data-sharing policies. Research projects producing or reusing geospatial datasets should plan for INSPIRE-compliant metadata and schemas in their DMP.

4. **Directive 2008/56/EC of the European Parliament and of the Council of 17 June 2008 establishing a framework for community action in the field of marine environmental policy (Marine Strategy Framework Directive)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2008/56/oj?locale=en)

   This directive sets the EU framework for achieving or maintaining Good Environmental Status (GES) in European marine waters through an ecosystem-based approach. Member States must conduct initial assessments, set targets, implement coordinated monitoring programmes, and make resulting marine environmental data accessible to the Commission, the European Environment Agency, and the public (consistent with INSPIRE). It is directly relevant to DMPs for oceanographic and marine research projects.

5. **Regulation (EC) No 223/2009 of the European Parliament and of the Council of 11 March 2009 on European statistics** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2009/223/oj?locale=en)

   This regulation establishes the legal framework for developing, producing, and disseminating European statistics through the European Statistical System (ESS), anchored in Eurostat and National Statistical Institutes. It codifies core statistical principles—professional independence, impartiality, objectivity, reliability, statistical confidentiality, and cost-effectiveness—and sets the legal basis for granting researchers controlled access to confidential statistical microdata for scientific purposes.

6. **Council Regulation (EC) No 723/2009 of 25 June 2009 on the Community legal framework for a European Research Infrastructure Consortium (ERIC)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2009/723/oj?locale=en)

   This regulation creates a dedicated European legal entity—the ERIC—to facilitate establishing and operating large-scale, cross-border research infrastructures of European interest. An ERIC holds legal personality recognised across all Member States and operates under statutes that must specify policies on user access, intellectual property rights, data management, and dissemination. Projects affiliated with an ERIC should align their DMP with the consortium's institutional data policies.

7. **Commission Regulation (EC) No 976/2009 of 19 October 2009 implementing Directive 2007/2/EC of the European Parliament and of the Council as regards the Network Services** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2009/976/oj?locale=en)

   Implementing the INSPIRE Directive, this regulation specifies the technical requirements, performance criteria, and quality-of-service standards (capacity, availability, and response time) for spatial Network Services—specifically discovery, view, download, and transformation services. Research infrastructures and public projects publishing geospatial outputs via web services (such as OGC services) can reference these rules when detailing data access and service reliability in a DMP.

8. **Commission Regulation (EU) No 1089/2010 of 23 November 2010 implementing Directive 2007/2/EC of the European Parliament and of the Council as regards interoperability of spatial data sets and services** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2010/1089/oj?locale=en)

   This implementing regulation defines binding technical arrangements for the interoperability and harmonisation of spatial datasets and services under INSPIRE. It establishes common rules for coordinate reference systems, code lists, identifiers, data encoding, portrayal, and metadata across the INSPIRE data themes. For research projects handling geographic or environmental datasets, referencing these specifications in a DMP ensures machine-actionable interoperability across European portals.

9. **Regulation (EU) No 1025/2012 of the European Parliament and of the Council of 25 October 2012 on European standardisation** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2012/1025/oj?locale=en)

   This regulation sets the legal framework for developing European standards and standardisation deliverables through CEN, CENELEC, and ETSI, as well as identifying ICT technical specifications eligible for public procurement. It promotes transparency, openness, and stakeholder participation (including SMEs and societal actors). In Research Data Management, it underpins the adoption of recognised open technical standards that foster long-term data interoperability and prevent vendor lock-in.

10. **Commission Regulation (EU) No 557/2013 of 17 June 2013 implementing Regulation (EC) No 223/2009 of the European Parliament and of the Council on European Statistics as regards access to confidential data for scientific purposes** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2013/557/oj)

    This regulation sets out the exact conditions and procedures under which recognised research entities may access confidential European statistical microdata held by Eurostat for scientific purposes. It distinguishes between secure-use files (accessible only in safe centres) and scientific-use files (modified to minimise identification risk), requiring formal accreditation, research proposals, and strict confidentiality undertakings that must be reflected in a project's DMP.

11. **Regulation (EU) No 910/2014 of the European Parliament and of the Council of 23 July 2014 on electronic identification and trust services for electronic transactions in the internal market (eIDAS)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2014/910/oj)

    The eIDAS Regulation establishes an EU-wide legal framework for cross-border electronic identification (eID) and trust services, including electronic signatures, seals, time stamps, registered delivery services, and website authentication certificates. Later updated by the European Digital Identity framework, it ensures legal equivalence of qualified electronic signatures across Member States—relevant in DMPs when documenting data authenticity, integrity, informed consent workflows, or trusted archiving.

12. **Regulation (EU) 2016/679 of the European Parliament and of the Council of 27 April 2016 on the protection of natural persons with regard to the processing of personal data and on the free movement of such data (General Data Protection Regulation – GDPR)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2016/679/oj?locale=en)

    The GDPR is the cornerstone EU law governing the processing of personal data. It mandates lawfulness, purpose limitation, data minimisation, security, and accountability, alongside data subject rights and rules on international transfers. While it grants specific safeguards and derogations for scientific research (e.g., Article 89), any DMP involving personal or pseudonymised data must specify the legal basis, anonymisation/security measures, retention periods, and Data Protection Impact Assessments (DPIAs).

13. **Directive (EU) 2016/943 of the European Parliament and of the Council of 8 June 2016 on the protection of undisclosed know-how and business information (trade secrets) against their unlawful acquisition, use and disclosure** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2016/943/oj)

    This directive harmonises civil remedies against the unlawful acquisition, use, or disclosure of trade secrets across the EU. Information qualifies as a trade secret if it is secret, has commercial value because of its secrecy, and is subject to reasonable steps to keep it confidential. In collaborative academia–industry projects, DMPs must document access restrictions, confidentiality controls, and embargo periods to protect partners' undisclosed know-how without undermining research integrity.

14. **Directive (EU) 2016/2102 of the European Parliament and of the Council of 26 October 2016 on the accessibility of the websites and mobile applications of public sector bodies** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2016/2102/oj?locale=en)

    This directive requires EU public sector bodies—including public universities and research institutes—to make their websites and mobile applications perceivable, operable, understandable, and robust according to European accessibility standards, and to publish accessibility statements with feedback mechanisms. When a research project delivers public data portals, web repositories, or interactive dashboards, its DMP should plan for accessibility compliance from the design phase.

15. **Regulation (EU) 2018/1807 of the European Parliament and of the Council of 14 November 2018 on a framework for the free flow of non-personal data in the European Union** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2018/1807/oj?locale=en)

    Complementing the GDPR, this regulation removes unjustified national data localisation restrictions for electronic data other than personal data, ensuring its free movement across the EU unless restricted on public security grounds. It also encourages self-regulatory codes of conduct to facilitate data porting and switching between cloud service providers. For DMPs, it supports selecting cross-border European cloud storage and avoiding vendor lock-in for non-personal research datasets.

16. **Directive (EU) 2019/790 of the European Parliament and of the Council of 17 April 2019 on copyright and related rights in the Digital Single Market** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2019/790/oj?locale=en)

    Modernising EU copyright rules for the digital era, this directive introduces mandatory exceptions that directly benefit research—most notably Article 3, which allows research organisations and cultural heritage institutions to carry out Text and Data Mining (TDM) on works to which they have lawful access, without contractual override, and to retain copies securely for scientific verification. DMPs involving TDM or third-party copyrighted corpora should document lawful access and secure storage arrangements.

17. **Regulation (EU) 2019/881 of the European Parliament and of the Council of 17 April 2019 on ENISA (the European Union Agency for Cybersecurity) and on ICT cybersecurity certification (Cybersecurity Act)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2019/881/oj?locale=en)

    The Cybersecurity Act grants a permanent mandate and expanded role to ENISA to support EU Member States and institutions in improving cyber resilience, and establishes an EU-wide framework for voluntary cybersecurity certification schemes for ICT products, services, and processes (including cloud services). When evaluating storage infrastructures or digital tools for a DMP, EU cybersecurity certification schemes offer a trusted benchmark for technical security assurance.

18. **Regulation (EU) 2019/1020 of the European Parliament and of the Council of 20 June 2019 on market surveillance and compliance of products** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2019/1020/oj?locale=en)

    This regulation strengthens market surveillance across the EU to ensure that harmonised products placed on the single market—including connected devices, scientific instruments, and products incorporating digital or AI components—comply with Union safety, health, and environmental legislation. It establishes information-sharing systems among authorities and compliance duties for economic operators. It is relevant to applied research and innovation projects transitioning prototypes or datasets toward market deployment.

19. **Directive (EU) 2019/1024 of the European Parliament and of the Council of 20 June 2019 on open data and the re-use of public sector information (Open Data Directive)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2019/1024/oj?locale=en)

    The Open Data Directive promotes the publication and re-use of public sector information in open, machine-readable formats, free of charge or at marginal cost. Crucially, Article 10 explicitly extends the directive to **publicly funded research data** already made publicly available through institutional or subject-based repositories, requiring Member States to adopt national open access policies following the *"as open as possible, as closed as necessary"* and FAIR principles—making it a central reference for DMPs.

20. **Regulation (EU) 2021/695 of the European Parliament and of the Council of 28 April 2021 establishing Horizon Europe – the Framework Programme for Research and Innovation** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2021/695/oj?locale=en)

    This regulation establishes Horizon Europe (2021–2027) and sets binding rules for participation, intellectual property, and Open Science. It mandates responsible Research Data Management in line with FAIR principles, requiring beneficiaries to draft and regularly update a DMP, deposit data in trusted repositories, and provide open access under the principle *"as open as possible, as closed as necessary"*, alongside open access to peer-reviewed publications. It is the primary funder mandate for EU-funded DMPs.

21. **Regulation (EU) 2021/696 of the European Parliament and of the Council of 28 April 2021 establishing the Union Space Programme and the European Union Agency for the Space Programme** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2021/696/oj)

    This regulation consolidates the EU's space activities—including Copernicus (Earth observation), Galileo, EGNOS, and Space Situational Awareness—under a single governance framework. Of particular importance to researchers, it reaffirms the full, free, and open data policy for Copernicus data and information, subject to specific security restrictions. DMPs for Earth observation, climate, or geospatial projects frequently reference Copernicus data policies for input reuse and downstream sharing.

22. **Regulation (EU) 2021/821 of the European Parliament and of the Council of 20 May 2021 setting up a Union regime for the control of exports, brokering, technical assistance, transit and transfer of dual-use items** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2021/821/oj?locale=en)

    This regulation controls the export and transfer of dual-use items—goods, software, and technology that can be used for both civil and military applications, including certain cyber-surveillance tools and encryption technologies. Crucially, controls cover intangible transfers of technology, such as sharing controlled technical data or software electronically outside the EU (with exemptions for basic scientific research and information in the public domain). DMPs must screen for dual-use risks before planning open sharing.

23. **Council Regulation (EU) 2021/1173 of 13 July 2021 on establishing the European High Performance Computing Joint Undertaking** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2021/1173/oj)

    This regulation establishes the EuroHPC Joint Undertaking to deploy and federate world-class supercomputing, exascale, and quantum computing infrastructures across Europe. It sets out governance, funding, and open access rules allowing European researchers from academia and industry to use EuroHPC supercomputers for scientific and innovation projects. Research DMPs relying on EuroHPC compute allocations should account for its access policies, data transfer workflows, and security requirements.

24. **Regulation (EU) 2022/868 of the European Parliament and of the Council of 30 May 2022 on European data governance (Data Governance Act – DGA)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2022/868/oj?locale=en)

    The Data Governance Act creates trusted mechanisms to facilitate voluntary data sharing across sectors and Member States. It establishes rules for the secure re-use of protected public-sector data (e.g., data subject to confidentiality, IP, or personal data protection) via anonymisation or secure processing environments, regulates neutral data intermediation services, and introduces a framework for recognised **data altruism** organisations supporting general-interest research. It is key for DMPs reusing protected public datasets.

25. **Regulation (EU) 2022/1925 of the European Parliament and of the Council of 14 September 2022 on contestable and fair markets in the digital sector (Digital Markets Act – DMA)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2022/1925/oj?locale=en)

    The DMA imposes ex-ante obligations on large digital platforms designated as "gatekeepers" to ensure fair and contestable digital markets. Among its data-related rules, gatekeepers must restrict cross-service combination of personal data without consent, provide effective real-time data portability, and ensure business users have free access to data generated through their activities on the platform. For DMPs, it is mainly relevant to research studying digital ecosystems or relying on platform portability APIs.

26. **Regulation (EU) 2022/2065 of the European Parliament and of the Council of 19 October 2022 on a Single Market For Digital Services (Digital Services Act – DSA)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2022/2065/oj?locale=en)

    The DSA establishes harmonised rules for online intermediaries, imposing enhanced transparency and systemic-risk obligations on Very Large Online Platforms (VLOPs) and Search Engines (VLOSEs). Of major significance for researchers, **Article 40** grants vetted researchers a legal right to request access to internal platform data to study systemic risks in the EU, alongside access to publicly accessible data. DMPs for social media or platform studies should document vetting procedures, lawful data collection, and security safeguards.

27. **Directive (EU) 2022/2555 of the European Parliament and of the Council of 14 December 2022 on measures for a high common level of cybersecurity across the Union (NIS 2 Directive)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2022/2555/oj)

    NIS 2 strengthens cybersecurity across the EU by expanding the scope of essential and important entities—including public administrations, digital infrastructures, and research organisations where designated by Member States—and imposing strict risk-management, supply-chain security, and incident-reporting duties. In a DMP, it informs institutional security requirements for data storage, network access controls, backup resilience, and breach-notification procedures.

28. **Directive (EU) 2022/2557 of the European Parliament and of the Council of 14 December 2022 on the resilience of critical entities** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2022/2557/oj?locale=en)

    Complementing NIS 2, this directive addresses the physical, environmental, and operational resilience of critical entities across key sectors such as energy, transport, health, water, space, and digital infrastructure. Member States must conduct national risk assessments and require designated operators to implement resilience plans and report disruptive incidents. For DMPs in infrastructure, energy, or disaster-risk research, it can justify access restrictions on sensitive facility or vulnerability data.

29. **Commission Implementing Regulation (EU) 2023/138 of 21 December 2022 laying down a list of specific high-value datasets and the arrangements for their publication and re-use** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg_impl/2023/138/oj?locale=en)

    Implementing the Open Data Directive, this regulation lists specific **High-Value Datasets (HVDs)** across six thematic categories—geospatial, earth observation and environment, meteorological, statistics, companies, and mobility. Public bodies holding these datasets must publish them free of charge, in machine-readable formats, via APIs and bulk downloads, under open licences (such as CC BY 4.0 or CC0). Public research institutions generating HVD-scope data should reflect these technical publication requirements in their DMPs.

30. **Regulation (EU) 2023/2854 of the European Parliament and of the Council of 13 December 2023 on harmonised rules on fair access to and use of data (Data Act)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2023/2854/oj?locale=en)

    The Data Act establishes cross-sectoral rules on who can access and use data generated by connected products (IoT) and related services, prohibits unfair B2B data-sharing contract clauses, facilitates switching between cloud and data-processing services, and allows public sector bodies to request private data in cases of exceptional need (such as public emergencies). For DMPs, it is relevant to projects involving IoT/sensor streams, academia–industry data agreements, or cloud portability.

31. **Regulation (EU) 2024/903 of the European Parliament and of the Council of 13 March 2024 laying down measures for a high level of public sector interoperability across the Union (Interoperable Europe Act)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2024/903/oj?locale=en)

    This regulation establishes a structured governance framework—centred on the Interoperable Europe Board and Portal—to advance cross-border interoperability of trans-European digital public services. It mandates interoperability assessments before adopting new binding requirements and promotes sharing and reusing open-source solutions, technical specifications, and semantic standards across public bodies. It guides DMPs for public research infrastructures developing interoperable European portals or services.

32. **Regulation (EU) 2024/1252 of the European Parliament and of the Council of 11 April 2024 establishing a framework for ensuring a secure and sustainable supply of critical raw materials (Critical Raw Materials Act)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2024/1252/oj?locale=en)

    This regulation sets EU benchmarks and governance mechanisms to secure resilient, sustainable supplies of strategic and critical raw materials through domestic extraction, processing, recycling, and supply-chain risk monitoring. Notably, it requires Member States to draw up national exploration programmes and make basic geological and mineral occurrence data publicly accessible online. It is relevant to DMPs in geosciences, mining, materials engineering, and circular-economy research.

33. **Regulation (EU) 2024/1689 of the European Parliament and of the Council of 13 June 2024 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj?locale=en)

    The AI Act introduces the EU's risk-based legal framework for AI, banning unacceptable-risk practices and imposing strict data governance, quality, transparency, technical documentation, and human-oversight obligations on high-risk AI systems and general-purpose AI models. Although AI systems developed solely for scientific R&D benefit from specific exemptions prior to market placement, DMPs for AI projects should document training-data provenance, copyright compliance, bias mitigation, and model documentation from the outset.

34. **Regulation (EU) 2024/2847 of the European Parliament and of the Council of 23 October 2024 on horizontal cybersecurity requirements for products with digital elements (Cyber Resilience Act – CRA)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2024/2847/oj?locale=en)

    The CRA sets mandatory cybersecurity requirements across the entire lifecycle of hardware and software products with digital elements placed on the EU market, covering secure-by-design development, vulnerability handling, and security updates. Free and open-source software developed outside commercial activity is excluded from its scope; however, research projects planning spin-offs, commercial software releases, or connected prototypes should align their software and data management plans with CRA security principles.

35. **Directive (EU) 2024/2853 of the European Parliament and of the Council of 23 October 2024 on liability for defective products** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2024/2853/oj)

    Updating the EU's strict product liability regime for the digital age, this directive explicitly classifies software, AI systems, and digital manufacturing files as "products" and recognises destruction or corruption of non-professional data as compensable damage. Purely non-commercial free and open-source software is excluded, yet applied research projects deploying commercialisable software, models, or digital tools should document validation, versioning, and licensing disclaimers in their DMP.

36. **Directive (EU) 2024/2881 of the European Parliament and of the Council of 23 October 2024 on ambient air quality and cleaner air for Europe (recast)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2024/2881/oj)

    Merging and strengthening previous EU air quality directives, this recast sets stricter 2030 pollutant limit values aligned more closely with WHO guidelines and harmonises air quality monitoring, modelling, and sampling protocols across Member States. It also reinforces timely, standardised public reporting of air quality data and indices. It is directly relevant to DMPs in atmospheric sciences, environmental monitoring, and public-health projects reusing or contributing to European air quality networks.

37. **Regulation (EU) 2024/3018 of the European Parliament and of the Council of 27 November 2024 amending Regulation (EC) No 223/2009 on European statistics** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2024/3018/oj)

    This regulation modernises the European Statistical System by enabling National Statistical Institutes and Eurostat to access privately held data for official statistics and rapid crisis responses, while improving secure data sharing across ESS members. It further streamlines legal pathways and privacy-enhancing technologies for providing researchers with controlled access to confidential microdata and emerging data sources—important considerations for DMPs in social, economic, and environmental sciences.

38. **Regulation (EU) 2025/327 of the European Parliament and of the Council of 11 February 2025 on the European Health Data Space (EHDS)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2025/327/oj)

    The EHDS Regulation strengthens individuals' control over their electronic health data (primary use) and establishes a harmonised, trustworthy EU framework for the **secondary use** of electronic health data for scientific research, innovation, and policy-making. Researchers obtain access to pseudonymised or anonymised health datasets via national Health Data Access Bodies within secure processing environments, with strict opt-out and governance rules that must be carefully planned in biomedical and clinical DMPs.

39. **Commission Delegated Regulation (EU) 2025/2050 of 1 July 2025 supplementing Regulation (EU) 2022/2065 as regards technical conditions and procedures for sharing data with vetted researchers** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg_del/2025/2050/oj)

    Operationalising Article 40(4) of the Digital Services Act, this delegated regulation defines the technical conditions and procedures for vetted researchers to request non-public data from Very Large Online Platforms and Search Engines through a central EU DSA Data Access Portal. It details platform data catalogues, Digital Services Coordinator review workflows, documentation duties, and secure processing environments—providing concrete operational requirements for DMPs in computational social science.

40. **Directive (EU) 2025/2360 of the European Parliament and of the Council of 12 November 2025 on soil monitoring and resilience (Soil Monitoring Law)** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2025/2360/oj)

    This directive establishes a coherent EU-wide framework for monitoring and assessing soil health through designated soil districts, harmonised physical, chemical, and biological descriptors, and regular sampling cycles, alongside national public georeferenced registers of contaminated sites. Research projects in agronomy, ecology, earth sciences, or environmental remediation should align their DMP sampling protocols, soil indicators, and geospatial metadata with these European standards.

41. **Regulation (EU) 2025/2455 of the European Parliament and of the Council of 26 November 2025 establishing a common data platform on chemicals** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2025/2455/oj?locale=en)

    This regulation establishes a one-stop-shop Common Data Platform on Chemicals managed by the European Chemicals Agency (ECHA), integrating chemicals data across EU agencies and legislation under explicit **FAIR** (Findable, Accessible, Interoperable, Reusable) principles. It promotes standard formats, controlled vocabularies, and a study-notification database to enhance transparency and reduce animal testing—making it directly relevant to DMPs in chemistry, toxicology, and environmental sciences.

42. **Council Regulation (EU) 2026/150 of 16 January 2026 amending Regulation (EU) 2021/1173 on establishing the European High Performance Computing Joint Undertaking** — [Official text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2026/150/oj)

    This amending regulation expands the EuroHPC Joint Undertaking's mandate with new pillars for deploying **AI Gigafactories** across Europe and advancing **quantum technologies**, fostering synergies between supercomputing, artificial intelligence, and quantum research infrastructures. Research DMPs relying on EuroHPC resources for large-scale AI training or hybrid quantum–HPC workflows should account for its updated compute access rules, data governance, and ethical AI requirements.

## Curated Legal Terminology Resources

Legal terms such as *"data"*, *"metadata"*, *"re-use"*, *"interoperability"*, or *"research organisation"* can carry slightly different definitions across EU legislative acts. Using authoritative legal definitions helps keep your DMP precise and consistent with European compliance requirements:

* **Dataset — [*Definitions of terms extracted from data-related European Union laws*](https://doi.org/10.5281/zenodo.12791247):** A curated, openly accessible Zenodo dataset collecting structured definitions of key data-related terms extracted directly from the EU regulations and directives listed above.
* **Interactive web example — [INGV Legal Definitions Portal](https://data.ingv.it/docs/definitions/):** A practical example developed by INGV showing how the Zenodo dataset can be published and explored interactively on the web, making it easier for researchers and Data Stewards to search, compare, and cite legal definitions across different EU acts.

:::{seealso}
* Return to the [**Legal Aspects overview**](./index.md).
:::
