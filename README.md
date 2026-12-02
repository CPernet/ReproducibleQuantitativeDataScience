# Reproducible Quantitative Data Science

This instructor guide accompanies a postgraduate course developed by Melanie Ganz and Cyril Pernet with guest lecturers Robert Oostenveld, Michael Hanke, Nikola Stikov, Russ Poldrack and Rasmus Rindom Riise (Copenhagen University Library, Research Service). Students use their own research projects to practise documenting data, verifying analyses and sharing research outputs.

We run the course over three blocks, with two days on data, two on coding and analysis, and a final day on sharing and publishing. We leave several months between blocks so students can apply what they learn to their own projects. Each lecture can also be taught on its own. Choose a topic below to open its folder, or follow the [teaching instructions](TEACHING-INSTRUCTIONS.md) for our full schedule, preparation steps and coursework briefs.

## [Part 1 · Data](01-data/)

Students learn how to store, document and track study data from collection onwards. After this block, we ask them to write a 2–3 page report on their current practices, changes they could make and barriers they face. An example of course work that a student volunteered to share can be seen in the [coursework folder](01-data/coursework/Rasmus/). 

| Topic folder | Lecture and teaching materials |
| --- | --- |
| [Definitions and origins](01-data/definitions_and_origins/) | Introduces reproducibility, replicability and generalizability and asks what makes a study difficult to reproduce. [Lecture slides](01-data/definitions_and_origins/1.01_Definitions%26Origins.pdf). |
| [Storing data and code](01-data/naming_files/) | Covers data management and file organisation. The folder contains 14 empty example files with inconsistent names. Students can use the names themselves to infer which files belong together and propose a naming convention. [Lecture slides](01-data/naming_files/1.02_StoringData%26Code.pdf). |
| [Data provenance](01-data/provenance/) | Students try to reproduce an analysis from the [notebook](01-data/provenance/ProvenanceInPractice.ipynb) and [ice cream dataset](01-data/provenance/MelsIceCreamHabits.csv). The folder includes a worked notebook and R and MATLAB solutions. [Lecture slides](01-data/provenance/1.03_DataProvenance.pdf). |
| [Reproducibility is hard](01-data/reproducibility_case_studies/) | Uses research case studies to discuss where reproducibility breaks down and what students could change in their own studies. [Lecture slides](01-data/reproducibility_case_studies/1.04_ReproducibilityIsHard.pdf). |
| [Protocols and preregistration](01-data/protocols_and_preregistration/) | Introduces protocol documentation, preregistration and registered reports. [Lecture slides](01-data/protocols_and_preregistration/1.05_Concepts%26Tools_doc%26preregistration.pdf). |
| [Data privacy and ethics](01-data/data_privacy_and_ethics/) | Uses cases to discuss privacy, ethics and GDPR when working with human research data. [Lecture slides](01-data/data_privacy_and_ethics/1.06_Data%20PrivacyEthic%26GDPR.pdf). |
| [Markdown for documentation](01-data/markdown/) | Students practise documenting a project using the [example Markdown file](01-data/markdown/MyFirstMarkdownFile.md) and accompanying images. [Lecture slides](01-data/markdown/1.07_Using_markdown_for_documentation.pdf). |
| [Version control and social coding](01-data/version_control/) | Includes a [step-by-step Git exercise](01-data/version_control/README.md), a Markdown file to version, and [shell and Git reference sheets](01-data/version_control/resources/). [Lecture slides](01-data/version_control/1.08_VersionControl_Mkd_SocialCoding.pdf). |


## [Part 2 · Coding and analysis](02-coding-and-analysis/)

Students examine how choices in code, statistical methods and software environments affect an analysis. We include peer code review and ask students to prepare a 10-minute presentation on changes made across the first two blocks.

| Topic folder | Lecture and teaching materials |
| --- | --- |
| [Programming](02-coding-and-analysis/programming/) | Introduces programming and literate programming in the context of reproducible analyses. [Lecture slides](02-coding-and-analysis/programming/2.01_Programming.pdf). |
| [Better coding](02-coding-and-analysis/better_coding/) | Covers coding practices and test design that students can apply when reviewing their own or a peer’s code. [Lecture slides](02-coding-and-analysis/better_coding/2.02_Better_coding.pdf). |
| [Computational analysis methods](02-coding-and-analysis/computational_analysis_methods/) | Introduces permutation tests, bootstrap methods and cross-validation, and the different questions they address. [Lecture slides](02-coding-and-analysis/computational_analysis_methods/2.03_Computational_analysis_methods.pdf). |
| [Agentic coding](02-coding-and-analysis/agentic_coding/) | Students specify an analysis and design tests for AI-generated code. The folder includes the [exercise instructions](02-coding-and-analysis/agentic_coding/create_basis.md) and [one possible solution](02-coding-and-analysis/agentic_coding/create_solution.md). [Lecture slides](02-coding-and-analysis/agentic_coding/2.04b_AI-assisted%20coding2026.pdf). |
| [Understanding p-values](02-coding-and-analysis/p_values/) | A computational practical on interpreting p-values, available as a [Jupyter notebook](02-coding-and-analysis/p_values/p_values.ipynb) and a [MATLAB script](02-coding-and-analysis/p_values/p_values.m). |
| [Hacking, HARKing and SHARKing](02-coding-and-analysis/hacking_harking_and_sharking/) | Examines how analysis and reporting decisions can distort research findings. [Lecture slides](02-coding-and-analysis/hacking_harking_and_sharking/2.06_Hacking_HARKing_and_SHARKING_your_research.pdf). |
| [Computational reproducibility](02-coding-and-analysis/computational_reprod/) | The [tutorial](02-coding-and-analysis/computational_reprod/tutorial/) and [instructor guide](02-coding-and-analysis/computational_reprod/INSTRUCTOR_GUIDE.md) follow one analysis from Python requirements through uv to Docker. To teach it independently of agentic coding, start with the [supplied project, data and tests](02-coding-and-analysis/computational_reprod/stage-01-requirements/). [Lecture slides](02-coding-and-analysis/computational_reprod/2.07c_ComputationReproducibillity2026.pdf). |

## [Part 3 · Sharing and publishing](03-sharing-and-publishing/)

Students consider which research outputs they can share and how readers and reviewers can assess a published result. In the full course, we finish with student presentations on the changes they implemented and those they still plan to make.

| Topic folder | Lecture and teaching materials |
| --- | --- |
| [Data sharing](03-sharing-and-publishing/data_sharing/) | Follows research outputs from raw data to figures and considers what can be shared, with whom and under which licensing conditions. [Lecture slides](03-sharing-and-publishing/data_sharing/3.01_DataSharing.pdf). |
| [Copyright and open access in publishing](03-sharing-and-publishing/copyright_and_open_access/) | Rasmus Rindom Riise follows an article from preprint to version of record and discusses how copyright transfer affects sharing and reuse in a PhD thesis. The lecture compares green, gold, hybrid and diamond open access and uses published articles to illustrate Creative Commons licences. [Lecture slides](03-sharing-and-publishing/copyright_and_open_access/Copyright%20and%20Open%20Access%20in%20publishing_23_11_26.pdf). |
| [Reproducible publishing](03-sharing-and-publishing/reproducible_publishing/) | Explores how publications can present the evidence behind a result and how readers can engage with material beyond the article PDF. [Lecture slides](03-sharing-and-publishing/reproducible_publishing/3.03_ReproducibleScienceInPublications.pdf). |
| [Peer review](03-sharing-and-publishing/peer_review/) | Introduces the history of peer review and opens a discussion of the strengths and limitations of current reviewing practices. [Lecture slides](03-sharing-and-publishing/peer_review/3.02_OpenPublishing.pdf). |

The [additional lectures](additional_lectures/) include the icebreaker and earlier slide versions. The [bibliography](literature/) is available in BibTeX, EndNote XML and CSV. See [curriculum versions](CURRICULUM-VERSIONS.md) for materials associated with each year.

## Prepare a cohort

1. Git clone locally and push as a new repository, such as the new student cohort cannot link to this repository. Typically, (a) TEACHING-INSTRUCTIONS.md become the new repository README.md (b) we remove lectures and push them one by one after the course, also editing the README.md. (c) Set your dates and submission route in the [report brief](01-data/coursework/ReadMe.md). That folder also contains a worked example that we usually do not share with students.  
_Note, each PDF published here is the 'teacher' copy with details on exercises and answers. The front page links to the google doc that you can 'save as copy' and edit as needed and export as pdf for your students._ 
2. Schedule the three teaching blocks several months apart so students can try changes in their own research between meetings. Ask students to use a project with data and code they can work on. 
3. Send the relevant preparation section of the teaching instructions before each block. Set up a shared wall or document for group discussion on Days 1–2. For Days 3–4, work through the [agentic coding exercise](02-coding-and-analysis/agentic_coding/) and the [computational reproducibility instructor guide](02-coding-and-analysis/computational_reprod/INSTRUCTOR_GUIDE.md). The second practical reuses the ice cream analysis from the first and follows it through a virtual environment, a uv lockfile and a Docker container.

## Assess participation

The course uses a pass/fail judgement based on active participation. The report, peer code review and final presentation give students opportunities to demonstrate that participation. In feedback, ask students to show changes they made, explain why it suits their project, and identify any changes they could only propose. Instructors adapting the course can adjust the assessment to local requirements.

## Licensing

The repository uses the [MIT License](LICENSE) for its code, including scripts and executable notebook examples. Lecture decks marked [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) may be shared and adapted with attribution. When sharing a deck or an adaptation, credit its authors, link to the licence and indicate any changes. Third-party figures and other separately credited material retain their own terms.
