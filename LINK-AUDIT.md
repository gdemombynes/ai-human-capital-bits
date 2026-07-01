# Link Audit — AI & Human Capital Bits archive site

Every hyperlink in the source PDF was wrapped in a Microsoft Defender for Cloud Apps (MCAS) proxy
(`mcas-proxyweb.mcas.ms/...originalUrl=...`, `.mcas.ms` domain suffixes, `McasTsid`/`McasCSRF` parameters).
All wrappers were stripped and the original destination URLs restored for the website.

All 187 unique external URLs were then checked. Direct HTTP checking is blocked by this build
environment's network policy, so verification was done via web-search evidence (URL/slug appearing
in search indexes, with title/topic matched against the link's anchor text).

## Summary

| Verdict | Count | Meaning |
|---|---|---|
| CONFIRMED | 142 | Exact URL (or same minus fragment/utm) found live in search indexes |
| LIKELY_OK | 24 | Page confirmed to exist (title/topic match); exact URL form not directly indexed (often paywalled/crawler-blocked domains such as NYT, WSJ, Guardian, Reuters, Business Insider) |
| INTERNAL_OR_UNINDEXABLE | 15 | Private/unindexable systems: World Bank SharePoint & newsletter-tracking redirects, LinkedIn posts, Notion sites, Dropbox share links, FT gift links, NotebookLM |
| FIXED | 2 | URL updated because the original had moved or was renamed (see below) |
| UNVERIFIED | 4 | No search evidence either way (e.g. very new SSRN/JAMA IDs, Cvent event GUID, Substack app-redirect) — left as published |

## URLs corrected

1. OECD TALIS 2024 report: `.../talis-2024-results-volume-i_e1ee39e2-en.html` → `https://www.oecd.org/en/publications/results-from-talis-2024_90df6235-en.html`
2. GenAI Mediocrity Trap paper (jin-li.org): `ai_and_mediocrity_trap.pdf` → `ai_and_motivation.pdf` (current filename; also on SSRN, abstract 5208163)

Additionally, four malformed URLs from the PDF were repaired (spaces percent-encoded in two SharePoint
URLs and one Stanford SCALE PDF; a stray `),` removed from an ILO URL), and two double-encoded
`?%3FMcasTsid` proxy remnants were removed.

## Notes

- Two links point to World Bank–internal SharePoint pages and three to `t.newsletterint.worldbank.org`
  tracking redirects; these will only resolve for World Bank staff (kept as published).
- Subscribe/Unsubscribe links were removed per the site brief.

## Full results

| URL | Verdict |
|---|---|
| http://www.jin-li.org/uploads/1/1/4/5/114595093/ai_and_mediocrity_trap.pdf | FIXED |
| https://academy.openai.com/ | CONFIRMED |
| https://aclanthology.org/P19-1355.pdf | CONFIRMED |
| https://agencyfund.notion.site/Digital-Green-1506311d558d80ff8265d144f2b09c13 | INTERNAL_OR_UNINDEXABLE |
| https://agencyfund.notion.site/Noora-Health-1506311d558d80558abbefba630f9987 | INTERNAL_OR_UNINDEXABLE |
| https://agencyfund.notion.site/Rocket-Learning-1506311d558d80a2a4d1c1e3ae1ec7c6#1576311d558d809d894fe4b5120e341d | INTERNAL_OR_UNINDEXABLE |
| https://agencyfund.notion.site/ai-for-global-development | INTERNAL_OR_UNINDEXABLE |
| https://ai-2027.com/ | CONFIRMED |
| https://ai.stanford.edu/blog/teaching/ | CONFIRMED |
| https://aiverifyfoundation.sg/ai-assurance/ | CONFIRMED |
| https://ape.socialcatalystlab.org/ | CONFIRMED |
| https://arxiv.org/abs/2103.09052 | CONFIRMED |
| https://arxiv.org/abs/2411.08563 | CONFIRMED |
| https://arxiv.org/abs/2605.21629 | CONFIRMED |
| https://arxiv.org/pdf/2402.14807#page=1.33 | CONFIRMED |
| https://arxiv.org/pdf/2412.10849 | CONFIRMED |
| https://arxiv.org/pdf/2506.08872v1 | CONFIRMED |
| https://arxiv.org/pdf/2508.12389 | CONFIRMED |
| https://arxiv.org/pdf/2508.20260 | CONFIRMED |
| https://assets.anthropic.com/m/218c82b858610fac/original/Economic-Index.pdf#page=17 | CONFIRMED |
| https://blog.google/outreach-initiatives/education/google-skills/ | LIKELY_OK |
| https://blogs.worldbank.org/en/education/is-ai-making-us-smarter-or-just-making-us-look-smart- | CONFIRMED |
| https://blogs.worldbank.org/en/investinpeople/a-warning-shot-for-human-capital--evidence-of-an-ai-learning-pen | CONFIRMED |
| https://blogs.worldbank.org/en/investinpeople/from-predictions-to-practice--what-ai-usage-data-reveals-about-t | CONFIRMED |
| https://blogs.worldbank.org/en/investinpeople/how-can-we-equip-people-to-ride-the-ai-wave | CONFIRMED |
| https://blogs.worldbank.org/en/investinpeople/turning-digital-potential-into-progress-for-people | CONFIRMED |
| https://carlhendrick.substack.com/p/the-death-of-the-university-degree | CONFIRMED |
| https://causalinf.substack.com/archive | CONFIRMED |
| https://cdn.openai.com/pdf/a794887b-5a77-4207-bb62-e52c900463f1/penda_paper.pdf | CONFIRMED |
| https://cdn.openai.com/pdf/d5eb7428-c4e9-4a33-bd86-86dd4bcf12ce/GDPval.pdf | CONFIRMED |
| https://cepr.org/publications/dp21577 | CONFIRMED |
| https://cipit.strathmore.edu/the-state-of-ai-in-africa-report/ | CONFIRMED |
| https://claudeblattman.com/about/ | CONFIRMED |
| https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai | CONFIRMED |
| https://dl.acm.org/doi/10.1145/3724499 | CONFIRMED |
| https://dl.acm.org/doi/abs/10.1287/opre.2018.1812 | LIKELY_OK |
| https://documents.worldbank.org/en/publication/documents-reports/documentdetail/099548105192529324 | CONFIRMED |
| https://documents1.worldbank.org/curated/en/099609411142514872/pdf/IDU-2c378d78-1beb-40e2-889c-a389b89cd321.pdf | CONFIRMED |
| https://documents1.worldbank.org/curated/en/099731109172514920/pdf/IDU-86373363-2741-4f78-a1cb-be22662e4459.pdf | CONFIRMED |
| https://doi.org/10.1007/s10648-026-10118-7 | CONFIRMED |
| https://doi.org/10.1073/pnas.2422633122 | CONFIRMED |
| https://economics.mit.edu/sites/default/files/2026-04/New-vs-More-ARE-20260315.pdf?utm_source=substack&utm_medium=email | CONFIRMED |
| https://econpapers.repec.org/RePEc:arx:papers:2504.21400?ref=nep-lma | LIKELY_OK |
| https://econpapers.repec.org/paper/arxpapers/2511.08785.htm | LIKELY_OK |
| https://erictopol.substack.com/p/when-doctors-with-ai-are-outperformed | CONFIRMED |
| https://escholarship.org/uc/item/32d6m0d1 | CONFIRMED |
| https://ezequielmolina-lang.github.io/wb-downloads-dashboard/hd-digital-ai.html | LIKELY_OK |
| https://giftarticle.ft.com/giftarticle/actions/redeem/9e1bd938-457a-4e89-9fa5-20cfb280289e | INTERNAL_OR_UNINDEXABLE |
| https://hai.stanford.edu/assets/files/ai_index_report_2026.pdf | CONFIRMED |
| https://hbr.org/2026/03/research-how-ai-is-changing-the-labor-market | CONFIRMED |
| https://ies.ed.gov/ncee/WWC/ | CONFIRMED |
| https://ifanyonebuildsit.com/ | CONFIRMED |
| https://impactai.worldbank.org/ | CONFIRMED |
| https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2847751 | UNVERIFIED |
| https://kai.ai/ | CONFIRMED |
| https://knightcolumbia.org/content/ai-as-normal-technology | CONFIRMED |
| https://laurenleek.substack.com/p/the-quiet-collapse-of-surveys-fewer | CONFIRMED |
| https://learn.microsoft.com/en-us/ai/ | CONFIRMED |
| https://live.worldbank.org/en/event/2026/spring-meetings-deliver-digital-health-care | CONFIRMED |
| https://live.worldbank.org/en/series/2026/spring-meetings | CONFIRMED |
| https://med.stanford.edu/healthcare-ai/projects.html | CONFIRMED |
| https://medinform.jmir.org/2025/1/e70857 | CONFIRMED |
| https://nate-miller.beehiiv.com/p/link-fixed-global-mapping-of-ai-in-chw-programs | LIKELY_OK |
| https://news.microsoft.com/source/latam/features/ai/world-bank-peru-teachers-copilot/?lang=en | CONFIRMED |
| https://notebooklm.google.com/notebook/86b08d5e-55b8-4731-b6b0-9e983ef5eafc/artifact/1597800c-5ea5-45a1-bc27-7c16f3ff41e1 | INTERNAL_OR_UNINDEXABLE |
| https://onlinelibrary.wiley.com/doi/abs/10.1111/ejed.70000 | CONFIRMED |
| https://onlinelibrary.wiley.com/doi/full/10.1002/aaai.12126 | CONFIRMED |
| https://openknowledge.worldbank.org/entities/publication/15e1ff08-15ae-4f7a-b2a8-d146e6c113ee | CONFIRMED |
| https://openknowledge.worldbank.org/entities/publication/fbf8b23f-b959-476e-bc51-10a0df1813da | CONFIRMED |
| https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4895486 | CONFIRMED |
| https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5604932 | CONFIRMED |
| https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6536142 | UNVERIFIED |
| https://press.princeton.edu/books/paperback/9780691260341/technology-and-the-rise-of-great-powers?srsltid=AfmBOorCHDOAwt2-VN0m14uJs587JR4vG65V0LmF4MZkm0ytzuw4oclR | CONFIRMED |
| https://pubmed.ncbi.nlm.nih.gov/40053785/ | CONFIRMED |
| https://pubmed.ncbi.nlm.nih.gov/40816301/ | CONFIRMED |
| https://pubsonline.informs.org/doi/abs/10.1287/opre.2013.1214 | LIKELY_OK |
| https://red-lines.ai/ | CONFIRMED |
| https://s3.amazonaws.com/fieldexperiments-papers2/papers/00817.pdf | LIKELY_OK |
| https://scale.stanford.edu/ai | CONFIRMED |
| https://scale.stanford.edu/sites/default/files/The%20Evidence%20Base%20on%20AI%20in%20K-12%20Report.pdf | CONFIRMED |
| https://substack.com/home/post/p-183739194 | UNVERIFIED |
| https://t.newsletterint.worldbank.org/r/?id=h2a22a137%2Ceed910a%2Cef04e65 | INTERNAL_OR_UNINDEXABLE |
| https://t.newsletterint.worldbank.org/r/?id=h2a382ced%2Ceeda111%2Cef08771 | INTERNAL_OR_UNINDEXABLE |
| https://t.newsletterint.worldbank.org/r/?id=h2a382ced%2Ceeda111%2Cef08775 | INTERNAL_OR_UNINDEXABLE |
| https://techcrunch.com/2025/06/17/amazon-expects-to-reduce-corporate-jobs-due-to-ai/ | CONFIRMED |
| https://voices.uchicago.edu/jlist/ | CONFIRMED |
| https://voxdev.org/topic/ai-and-development-economics-early-evidence-and-how-keep | CONFIRMED |
| https://web.cvent.com/event/72375d68-fa53-44f2-9623-81609885b14b/summary | UNVERIFIED |
| https://worldbankgroup.sharepoint.com/sites/HumanCapital/SitePages/PublishingPages/DRIVE%20for%20People-%20Un-1753274286430.aspx | INTERNAL_OR_UNINDEXABLE |
| https://worldbankgroup.sharepoint.com/sites/HumanCapital/SitePages/PublishingPages/Human%20Capital%20Talks%20-1715124440044.aspx?csf=1&web=1&e=n4Anuk&OR=Teams-HL&CT=1715227930085&cid=33c73ff3-0bc0-4aff-b16b-4607f6c44ee4 | INTERNAL_OR_UNINDEXABLE |
| https://www.aeaweb.org/articles?id=10.1257%2Fpol.20180612&itid=lk_inline_enhanced-template | CONFIRMED |
| https://www.annualreviews.org/content/journals/10.1146/annurev-economics-091823-025129 | CONFIRMED |
| https://www.anthropic.com/engineering/AI-resistant-technical-evaluations | CONFIRMED |
| https://www.anthropic.com/learn | CONFIRMED |
| https://www.anthropic.com/research/anthropic-economic-index-january-2026-report | CONFIRMED |
| https://www.anthropic.com/research/anthropic-economic-index-september-2025-report | CONFIRMED |
| https://www.anthropic.com/research/anthropic-institute-agenda | CONFIRMED |
| https://www.anthropic.com/research/economic-index-march-2026-report | CONFIRMED |
| https://www.anthropic.com/research/labor-market-impacts | CONFIRMED |
| https://www.brookings.edu/articles/what-the-research-shows-about-generative-ai-in-tutoring/ | CONFIRMED |
| https://www.businessinsider.com/salesforce-internal-ai-career-coaches-upskill-employees-2025-5 | LIKELY_OK |
| https://www.cgdev.org/blog/ai-evaluation-framework-for-the-development-sector | CONFIRMED |
| https://www.cgdev.org/blog/cutting-through-noise-four-investments-funders-can-make-raise-bar-ai-evaluation | CONFIRMED |
| https://www.cgdev.org/blog/london-convening-30-experts-align-how-evaluate-generative-ai-products-lmics | CONFIRMED |
| https://www.cgdev.org/event/evaluating-ai-whats-new-and-why-development-sector-should-care | CONFIRMED |
| https://www.chathamhouse.org/2025/08/eus-new-ai-code-practice-has-its-critics-will-be-valuable-global-governance | CONFIRMED |
| https://www.coursera.org/specializations/critical-thinking | CONFIRMED |
| https://www.dallasfed.org/research/economics/2026/0224 | CONFIRMED |
| https://www.darioamodei.com/essay/the-adolescence-of-technology | CONFIRMED |
| https://www.ddg.fr/actualite/the-african-declaration-on-artificial-intelligence-a-historic-milestone-for-continental-sovereignty-and-innovation | CONFIRMED |
| https://www.digitalistpapers.com/volume2#theessays | CONFIRMED |
| https://www.dropbox.com/scl/fi/hykim1ibst4kkv5kunoi1/50_minutes_ResearchEd_Oct_11_2025.pptx?rlkey=1jdv9ied03jtdto38y5fbd82d&dl=0 | INTERNAL_OR_UNINDEXABLE |
| https://www.economist.com/briefing/2025/12/04/at-home-and-at-school-ai-is-transforming-childhood | CONFIRMED |
| https://www.economist.com/finance-and-economics/2025/10/23/can-ai-make-the-poor-world-richer | CONFIRMED |
| https://www.ft.com/content/471b5eba-2a71-4650-a019-e8d4065b78a0 | CONFIRMED |
| https://www.gatesnotes.com/expanding-access-to-health-care-through-ai | CONFIRMED |
| https://www.goodreads.com/book/show/217432753-the-ai-con | CONFIRMED |
| https://www.goodreads.com/en/book/show/210319458-ai-snake-oil | LIKELY_OK |
| https://www.healthcareitnews.com/news/new-chatehr-tool-enables-clinical-conversation-stanford | CONFIRMED |
| https://www.hrw.org/feature/2026/05/13/algorithms-of-exploitation/rights-abuses-in-the-gig-economy-and-the-global-fight | CONFIRMED |
| https://www.ictworks.org/promise-progress-and-persistent-educational-technology-challenges/ | CONFIRMED |
| https://www.ilo.org/international-labour-conference/114th-session-international-labour-conference | CONFIRMED |
| https://www.ilo.org/publications/generative-ai-and-jobs-refined-global-index-occupational-exposure | CONFIRMED |
| https://www.ilo.org/resource/article/how-might-generative-ai-impact-different-occupations#employmenteffect | CONFIRMED |
| https://www.ilo.org/topics-and-sectors/artificial-intelligence | CONFIRMED |
| https://www.imda.gov.sg/resources/press-releases-factsheets-and-speeches/press-releases/2025/singapore-launches-new-tools-to-help-businesses-protect-data-and-deploy-ai-in-a-trusted-ecosystem | CONFIRMED |
| https://www.jmir.org/2025/1/e71591 | CONFIRMED |
| https://www.laurabates.co.uk/author | CONFIRMED |
| https://www.linkedin.com/feed/update/urn:li:activity:7441207581089480704/ | INTERNAL_OR_UNINDEXABLE |
| https://www.linkedin.com/posts/jukkasihvonen_academicresearch-claudecode-datascience-activity-7416403440261664768-w9VZ/ | INTERNAL_OR_UNINDEXABLE |
| https://www.linkedin.com/posts/linkedin-news_whos-struggling-most-with-their-employment-activity-7323713456933605377-lPGt | INTERNAL_OR_UNINDEXABLE |
| https://www.microsoft.com/en-us/research/wp-content/uploads/2025/12/New-Future-Of-Work-Report-2025.pdf | CONFIRMED |
| https://www.nature.com/articles/d41586-025-04053-w.epdf?sharing_token=wKWy9SGW457__4HKz73nv9RgN0jAjWel9jnR3ZoTv0OTLh_x9hb4BMRhXPCAux1UzW3Sb6v70af3iJpfMP4UgkzR3wePfwKoep8K3eaaj57Yulv6c9nTMeV8VfVhzFNnEWnFuNUJmvceJ7YuLU-Kf8tF-A2cc3blRN7D9vR2zQs%3D | LIKELY_OK |
| https://www.nature.com/articles/s41586-022-04484-9 | CONFIRMED |
| https://www.nature.com/articles/s41598-025-97652-6 | CONFIRMED |
| https://www.nature.com/articles/s44360-026-00082-5 | CONFIRMED |
| https://www.nber.org/papers/w32125 | CONFIRMED |
| https://www.nber.org/papers/w33777 | CONFIRMED |
| https://www.nber.org/papers/w33924 | CONFIRMED |
| https://www.nber.org/papers/w34660 | CONFIRMED |
| https://www.nber.org/papers/w34854 | CONFIRMED |
| https://www.nber.org/papers/w34950 | CONFIRMED |
| https://www.nber.org/system/files/working_papers/w34255/w34255.pdf | CONFIRMED |
| https://www.nber.org/system/files/working_papers/w34255/w34255.pdf#page=30 | CONFIRMED |
| https://www.nber.org/system/files/working_papers/w34256/w34256.pdf#page=3.09 | CONFIRMED |
| https://www.nber.org/system/files/working_papers/w34730/w34730.pdf | LIKELY_OK |
| https://www.newyorker.com/culture/open-questions/two-paths-for-ai | CONFIRMED |
| https://www.newyorker.com/culture/open-questions/what-if-ai-doesnt-get-much-better-than-this | LIKELY_OK |
| https://www.newyorker.com/news/the-financial-page/the-ai-profits-drought-and-the-lessons-of-history | CONFIRMED |
| https://www.nobelprize.org/prizes/economic-sciences/2025/press-release/ | CONFIRMED |
| https://www.nobelprize.org/uploads/2025/10/advanced-economicsciencesprize2025.pdf | LIKELY_OK |
| https://www.norc.org/research/library/promise-pitfalls-ai-augmented-survey-research.html | CONFIRMED |
| https://www.nytimes.com/2025/09/16/podcasts/the-daily/chatgpt-ai-delusions.html | LIKELY_OK |
| https://www.nytimes.com/2026/01/16/podcasts/jonathan-haidt-strikes-again-what-you-vibecoded-an-update-on-the-forkiverse.html | LIKELY_OK |
| https://www.oecd.org/en/publications/ai-and-the-future-of-social-protection-in-oecd-countries_7b245f7e-en.html | CONFIRMED |
| https://www.oecd.org/en/publications/talis-2024-results-volume-i_e1ee39e2-en.html | FIXED |
| https://www.oneusefulthing.org/p/claude-code-and-what-comes-next | CONFIRMED |
| https://www.path.org/our-impact/media-center/path-launches-artifical-intelligence-clinical-trial/ | CONFIRMED |
| https://www.pbs.org/newshour/show/the-new-age-of-sexism-explores-how-misogyny-is-replicated-in-ai-and-emerging-tech | CONFIRMED |
| https://www.pwc.com/gx/en/ai-services/ai-works-for-governments.pdf | CONFIRMED |
| https://www.pwc.com/gx/en/ai-services/ai-works-for-governments.pdf#page=30 | CONFIRMED |
| https://www.reuters.com/world/americas/latin-american-countries-launch-own-ai-model-september-2025-06-17/ | LIKELY_OK |
| https://www.sciencedirect.com/science/article/pii/S0304407624002963 | CONFIRMED |
| https://www.sciencedirect.com/science/article/pii/S1478409225000214 | CONFIRMED |
| https://www.skills.google/ | CONFIRMED |
| https://www.tandfonline.com/doi/full/10.1080/17487870.2025.2579039 | CONFIRMED |
| https://www.theguardian.com/technology/2025/jun/14/workers-in-uk-need-to-embrace-ai-or-risk-being-left-behind-minister-says | LIKELY_OK |
| https://www.turing.ac.uk/sites/default/files/2025-05/understanding_the_impacts_of_generative_ai_use_on_children_-_recommendations.pdf | CONFIRMED |
| https://www.turing.ac.uk/sites/default/files/2025-06/understanding_the_impacts_of_generative_ai_use_on_children_-_wp1_report.pdf | CONFIRMED |
| https://www.unesco.org/en/weeks/digital-learning | CONFIRMED |
| https://www.vatican.va/content/leo-xiv/en/encyclicals/documents/20260515-magnifica-humanitas.html | CONFIRMED |
| https://www.wheresyoured.at/the-haters-gui | CONFIRMED |
| https://www.who.int/initiatives/global-initiative-on-ai-for-health | CONFIRMED |
| https://www.who.int/news/item/23-05-2025-world-health-assembly-endorses-extension-of-the-global-digital-health-strategy-to-2027 | CONFIRMED |
| https://www.worldbank.org/en/events/2025/07/22/abcde-2025#tabs-5f4d354e72-item-eff76125d8-tab | CONFIRMED |
| https://www.worldbank.org/en/events/2025/09/29/ai-future-human-capital-global-south-george-washington-university-knowledge-symposium | LIKELY_OK |
| https://www.worldbank.org/en/events/2025/09/29/ai-future-human-capital-global-south-george-washington-university-knowledge-symposium#1 | LIKELY_OK |
| https://www.worldbank.org/en/events/2025/10/17/science-ai-for-development-impact#tabs-25f8b57be3-item-b14a5eb924-tab | CONFIRMED |
| https://www.worldbank.org/en/events/2025/11/04/global-dpi-summit-2025 | CONFIRMED |
| https://www.wsj.com/tech/ai/anthropic-claude-ai-vending-machine-agent-b7e84e34?st=NFJF7k&reflink=desktopwebshare_permalink | LIKELY_OK |
| https://www.youtube.com/live/SVkv-AtRBDY?t=6945s | CONFIRMED |
| https://www.youtube.com/watch?v=McYBgZrORi4&t=3227s | CONFIRMED |
| https://www.youtube.com/watch?v=RB_WmoH5nQ4 | LIKELY_OK |
| https://www.youtube.com/watch?v=VoRbPxyo2uU | LIKELY_OK |
| https://www.youtube.com/watch?v=Vw0XjhfAWis | CONFIRMED |
| https://www.youtube.com/watch?v=rGAA59JTBtg | CONFIRMED |
| https://yanagizawadrott.com/wp-content/uploads/2025/05/FindingTalent_AgeofAI.pdf | LIKELY_OK |
