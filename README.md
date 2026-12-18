# AI Job Scraper

This repository automatically scrapes AI internship and engineer positions from multiple job boards and updates this README with the latest opportunities.

## Latest Job Opportunities

*Last updated: 2026-12-18 15:34:52 UTC*

| logo                                                                                                                                | title                                                                                       | company                      | location                            | job_type             | apply                                                                                                         |   age (d) |
|:------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------|:-----------------------------|:------------------------------------|:---------------------|:--------------------------------------------------------------------------------------------------------------|----------:|
| <img src="https://logo.clearbit.com/omterra.com" width="32" height="32" alt="Omterra logo">                                         | Stage - Effet du changement climatique sur éoliennes                                        | Omterra                      | Saint-Étienne-du-Rouvray, N, France | fulltime             | [![Apply](https://img.shields.io/badge/Apply-brightgreen)](https://fr.indeed.com/viewjob?jk=e6061582fefe244f) |         9 |
| <img src="https://logo.clearbit.com/wienerberger.com" width="32" height="32" alt="Wienerberger logo">                               | Stage en Maintenance F/H                                                                    | Wienerberger                 | Chagny, BFC, France                 | fulltime             | [![Apply](https://img.shields.io/badge/Apply-brightgreen)](https://fr.indeed.com/viewjob?jk=8ec739595bf15ec6) |         9 |
| <img src="https://logo.clearbit.com/experienceinternshipcanada.com" width="32" height="32" alt="Experience Internship Canada logo"> | Stage Data Scientist - IT (H/F) - Canada                                                    | Experience Internship Canada | Paris, A8, France                   | internship           | [![Apply](https://img.shields.io/badge/Apply-brightgreen)](https://fr.indeed.com/viewjob?jk=538b959183554bb6) |        14 |
| <img src="https://logo.clearbit.com/experienceinternshipcanada.com" width="32" height="32" alt="Experience Internship Canada logo"> | Stage Intelligence Artificielle - IT (H/F) - Canada                                         | Experience Internship Canada | Paris, A8, France                   | internship           | [![Apply](https://img.shields.io/badge/Apply-brightgreen)](https://fr.indeed.com/viewjob?jk=8498c1e04ff2f7a3) |        14 |
| <img src="https://logo.clearbit.com/axafrance.com" width="32" height="32" alt="AXA / France logo">                                  | AXA Health International - Data Scientist Intern F/H                                        | AXA / France                 | Puteaux, A8, France                 | parttime, internship | [![Apply](https://img.shields.io/badge/Apply-brightgreen)](https://fr.indeed.com/viewjob?jk=8223d8728f13c1a2) |        14 |
| <img src="https://logo.clearbit.com/sia.com" width="32" height="32" alt="SIA logo">                                                 | Final Year Internship Consultant - Risk & Sustainability                                    | SIA                          | Paris, A8, France                   | fulltime             | [![Apply](https://img.shields.io/badge/Apply-brightgreen)](https://fr.indeed.com/viewjob?jk=a11cde0b42c0d793) |        16 |
| <img src="https://logo.clearbit.com/omterra.com" width="32" height="32" alt="Omterra logo">                                         | Stagiaire - Émulateur de Charges pour éoliennes (h/f)                                       | Omterra                      | Saint-Étienne-du-Rouvray, N, France | fulltime             | [![Apply](https://img.shields.io/badge/Apply-brightgreen)](https://fr.indeed.com/viewjob?jk=4449fc9f4d3ce9f3) |        17 |
| <img src="https://logo.clearbit.com/omterra.com" width="32" height="32" alt="Omterra logo">                                         | Stage – Etude de l'instationnarité sur les effets de sillage                                | Omterra                      | Saint-Étienne-du-Rouvray, N, France | fulltime             | [![Apply](https://img.shields.io/badge/Apply-brightgreen)](https://fr.indeed.com/viewjob?jk=7d77f814241b540c) |        17 |
| <img src="https://logo.clearbit.com/omterra.com" width="32" height="32" alt="Omterra logo">                                         | Stage – Validation des modèles de réanalyse atmosphérique par données SCADA éoliennes (f/h) | Omterra                      | Saint-Étienne-du-Rouvray, N, France | fulltime             | [![Apply](https://img.shields.io/badge/Apply-brightgreen)](https://fr.indeed.com/viewjob?jk=463de4a76f707a2d) |        17 |
| <img src="https://logo.clearbit.com/eseo.com" width="32" height="32" alt="ESEO logo">                                               | Stagiaire en Mathématiques appliquées aux réseaux de neurones (F/H)                         | ESEO                         | Dijon, BFC, France                  | fulltime, internship | [![Apply](https://img.shields.io/badge/Apply-brightgreen)](https://fr.indeed.com/viewjob?jk=741486a3a6aac0fa) |        25 |

## How it works

This project uses GitHub Actions to:
1. Scrape jobs from Indeed, LinkedIn, Glassdoor, Google, and Naukri
2. Filter for AI scientist/engineer internships near Paris, France  
3. Process and format the results
4. Update this README automatically

The scraping runs on a schedule and is powered by the [jobspy](https://github.com/Bunsly/JobSpy) library.
