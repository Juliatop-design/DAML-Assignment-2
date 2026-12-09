Assignment 2 – Health and Social Care on GOV.UK

A) Permission
For this assignment, I chose GOV.UK as my source.

I checked the robots.txt file, which contains the following rules:
User-agent: *
Disallow: /*/print$
Disallow: /search/all*

The pages I used do not fall under these restrictions.

I also checked the terms and conditions of GOV.UK. The website states: "You can reproduce content published on GOV.UK under the OGL (Open Government Licence) as long as you follow the licence’s conditions."

I included the original URLs in my dataset and waited at least one second between requests.

Source: GOV.UK, Department of Health and Social Care. Content covered by the Open Government Licence v3.0 is attributed to the original source.

Sources:
https://www.gov.uk/robots.txt
https://www.gov.uk/help/terms-conditions
https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/

B) Scraping
I collected articles from the Department of Health and
Social Care on GOV.UK. I used requests to download the
pages and BeautifulSoup to extract the first paragraph
of each article. I removed extra whitespace and excluded
the pilot articles, duplicate URLs and unsuitable texts.

The final dataset contains 69 texts and I saved it as
data.csv.

One limitation is that some texts are very short and
provide little context. This can make it more difficult
to choose the correct label. Also, the order of the
articles on GOV.UK can change over time, which means
that scraping the website again may result in a
different dataset.

C) The Annotation Task
The goal of my annotation task is to identify the main focus of the actions or improvements described in UK government articles about health and social care. The unit of annotation is the first paragraph of each article.

I created four labels: prevention, diagnosis_treatment, healthcare_system and other. Each text receives exactly one label.

I chose this task because it is interesting to see whether the government mainly focuses on preventing health problems, treating existing health problems or improving the healthcare system. These categories can sometimes overlap, which makes the annotation task challenging.

D) The Pilot
Eva and I independently annotated the same 20 texts using the first version of my guidelines. We agreed on 16 out of 20 texts, resulting in a percentage agreement of 80% and a Cohen's kappa of 0.710. This suggests that the guidelines were pretty clear, but there was still room for improvement.

Three of the four disagreements involved the label other. The remaining disagreement was between prevention and diagnosis_treatment.

In the second version of the guidelines, I clarified the definitions of the labels. I added more explanation about healthcare staff, unpaid carers, general health promotion and the treatment of existing health problems. The original pilot annotations remained unchanged

E) The Main Round
For the main round, I annotated 20 new texts using the second version of my guidelines. The revised guidelines made it easier to choose between the different labels.

However, some texts were still difficult to classify. For example, item_7 discusses recognising breast cancer. This could fit both prevention and diagnosis_treatment, because raising awareness and detecting a disease can overlap.

In the main round, I used healthcare_system 14 times, prevention 3 times and diagnosis_treatment 3 times. I did not use the label other.

F) Classmate and AI use

I worked with Eva Vinke during the pilot round. We annotated the same 20 texts independently using the first version of my guidelines. 

I used Claude whenever I encountered an error. Instead of asking it to provide the answer directly, I asked it to explain what went wrong and give me hints so that I could solve the problem myself.
