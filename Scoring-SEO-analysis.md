The SEO analysis is a collection of assessments that check how well a post performs with respect to SEO. Below is a detailed overview of how scores for the readability assessments are calculated, as well as the feedback that each assessment returns.

At the moment, the exact way in which many of the assessments work depends on the language of the user, as well as on which version of the plugin they are using (free or premium). This is because of the continuous development of morphological support, and the fact that some morphology features are currently restricted to the premium version. These differences in language- and version-dependent functionalities are also outlined below.

## How do the assessments work for my language and plugin version?

There are three functionalities that depend on the user's language and/or plugin version:

* **Whether or not function words are filtered out from the keyphrase**. Function words are words that carry little meaning on their own (examples: _my_, _to_, _of_, _very_). They are therefore unimportant to Google, and it makes little sense to consider them in our keyphrase-related assessments. 

* **Whether or not it is possible to add synonyms to the keyphrase**. For example, if a user Premium users can add synonyms of their keyphrase (e.g. keyphrase: bike, synonym: bicycle) which will then be considered in some of the keyphrase-related assessments. 

* **Whether or not morphological forms of the keyphrase are generated**. For example, if a keyphrase contains the word _bike_, all possible forms of the word are generated (_bikes_, _bike's_, _biking_, _biked_...) and considered in the assessments. 





## How are individual bullets assigned?

|Individual score | Rating |
|------|------|
| 0 (if it is not explicitly set as a score) | Feedback (gray) |
| ≤4 | Bad (red circle) |
| 5-7 | OK (orange circle) |
| 8-10 | Good (Green circle) |

## How is the overall score calculated?

* Overall score = (sum of individual scores)/(number of results *9 ) * 10
* Round this number.

## Individual assessments
### 1) Keyword in first paragraph (IntroductionKeywordAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Red | 3 | No focus keyword in first paragraph | The focus keyword doesn't appear in the first paragraph of the copy. Make sure the topic is clear immediately. |
| Green | 9 | Focus keyword appears in first paragraph | The focus keyword appears in the first paragraph of the copy. |

### 2) Keyword length (KeyphraseLengthAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Red | -999 | No focus keyword set | No focus keyword was set for this page. If you do not set a focus keyword, no score can be calculated. |
| Gray | 0 | Key phrase length > 10 words | The keyphrase is over 10 words, a keyphrase should be shorter. |

### 3) Keyword density (KeywordDensityAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Red | -50 | kd > 3.5 | The exact-match keyword density is X which is way over the advised 2.5% maximum; the focus keyword was found X times. |
| Red | -10 | 2.5 < kd ≤ 3.5 | The exact-match keyword density is X which is over the advised 2.5% maximum; the focus keyword was found X times. |
| Red | 4 | 0 kd | The exact-match keyword density is X, which is too low; the focus keyword was found 0 times. |
| Red | 4 | 0 < kd ≤ 0.5 | The exact-match keyword density is X, which is too low; the focus keyword was found X times. |
| Green | 9 | 0.5 < kd ≤ 2.5 | The exact-match keyword density is X, which is great. the focus keyword was found X times. |

### 4) Keyword contains stopwords (KeywordStopWordsAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Gray | 0 | Number of stopwords > 0 | The focus keyword contains X stop words. This may or may not be wise depending on the circumstances. Learn more about the stop words. |

### 5) Keyword is in meta description (MetaDescriptionKeywordAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Red | 3 | 0 keyword matches | A meta description has been specified, but it does not contain the focus keyword. |
| Green | 9 | >0 keyword matches | The meta description contains the focus keyword. |

### 6) Length of meta description (MetaDescriptionLengthAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Red | 1 | No meta description | No meta description has been specified. Search engines will display copy from the page instead. |
| Orange (corner stone: red) | 6 (corner stone: 3) | Meta description ≤ 120 characters | The meta description is under X characters long. However, up to X characters are available. |
| Orange (corner stone: red) | 6 (corner stone: 3) | Meta description ≥ 156 characters | The meta description is over X characters. Reducing the length will ensure the entire description will be visible. |
| Green | 9 | Meta description between 120 and 156 | The meta description has a nice length. |

### 7) Keyword in subheadings (SubHeadingsKeywordAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Orange (corner stone: red) | 6 (corner stone: 3) | No subheading contains keyword | You have not used the focus keyword in any subheading (such as an H2) in your copy. |
| Green (corner stone: orange) | 9 (corner stone: 6) | Keyword in 1 subheading | The focus keyword appears in X (out of X) subheadings in your copy. |
| Green | 9 | Keyword in more than one subheading | The focus keyword appears in X (out of X) subheadings in your copy. |

### 8) Competing links (TextCompetingLinksAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Red | 2 | There’s a link containing the focus keyword | You're linking to another page with the focus keyword you want this page to rank for. Consider changing that if you truly want this page to rank. |

### 9) Keyword in image alt attributes (TextImagesAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Red | 3 | No images | No images appear in this page, consider adding some as appropriate. |
| Orange (corner stone: red) | 6 (corner stone: 3) | There are images with alt attributes that aren't the keyword | The images on this page do not have alt attributes containing the focus keyword. |
| Orange (corner stone: red) | 6 (corner stone: 3) | There are images with alt attributes; no focus keyword has been set | The images on this page contain alt attributes. |
| Orange (corner stone: red) | 6 (corner stone: 3) | Images don’t have alt attributes | The images on this page are missing alt attributes. |
| Green | 9 | Images have alt-text & they contain the focus keyword | The images on this page contain alt attributes with the focus keyword. |

### 10) Text length (TextLengthAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Red | -20 | Between 0 and 100 words (cornerstone: between 0 and 0) | The text contains X words. This is far below the recommended minimum of 300 words. Add more content that is relevant for the topic. |
| Red | -10 (cornerstone: -20) | Between 100 and  200 words (cornerstone: between 0 and 300) | The text contains X words. This is far below the recommended minimum of 300 words. Add more content that is relevant for the topic. |
| Red | 3 (cornerstone: -20) | Between 200 and and 250 words (cornerstone: between 300 and 400) | The text contains X words. This is below the recommended minimum of 300 words. Add more content that is relevant for the topic. |
| Orange | 6 | Between 250 and 300 words (cornerstone: between 400 and 900) | The text contains X words. This is slightly below the recommended minimum of 300 words. Add a bit more copy. |
| Green | 9 | More than 300 words (cornerstone: 900) | The text contains X words. This is more than or equal to the recommended minimum of 300 words. |

### 11) Outbound links (OutboundLinksAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Orange (cornerstone: red) | 6 (cornerstone: 3) | No links | No outbound links appear in this page, consider adding some as appropriate. |
| Orange | 7 | All links are no-followed | This page has X outbound link(s), all nofollowed. |
| Green | 8 | There are both followed and no-followed links | This page has X nofollowed outbound link(s) and X normal outbound link(s). |
| Green | 9 | All links are followed | This page has X outbound link(s). |


### 12) Internal links (InternalLinksAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Red | 3 | No internal links | No internal links appear in this page, consider adding some as appropriate. |
| Orange | 7 | Only no-followed internal links | This page has X internal link(s), all nofollowed. |
| Green | 8 | There are both followed and no-followed internal links | This page has X nofollowed internal link(s) and X normal internal link(s). |
| Green | 9 | All internal links are followed | This page has X internal link(s). |

### 13) Page title keyword assessment (TitleKeywordAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Red | 2 | No keyword matches in the SEO title | The focus keyword X does not appear in the SEO title. |
| Orange | 6 | SEO title contains the focus keyword (but not at beginning) | The SEO title contains the focus keyword, but it does not appear at the beginning; try and move it to the beginning. |
| Green | 9 | SEO title contains the focus keyword at beginning | The SEO title contains the focus keyword, at the beginning which is considered to improve rankings. |

### 14) Title width (PageTitleWidthAssesment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Red | 1 | No title | Please create an SEO title. |
| Red | 3 | Title width > 600 px | The SEO title is wider than the viewable limit. |
| Orange (cornerstone: red) | 6 (cornerstone: 3) | Title width < 300 px | The SEO title is too short. Use the space to add keyword variations or create compelling call-to-action copy. |
| Green | 9 | Title width between 400 and 600 px | The SEO title has a nice length. |

### 15) URL keyword assessment (UrlKeywordAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Orange (cornerstone: red) | 6 (cornerstone: 3) | No keyword in URL | The focus keyword does not appear in the URL for this page. If you decide to rename the URL be sure to check the old URL 301 redirects to the new one! |
| Green | 9 | URL contains keyword | The focus keyword appears in the URL for this page. |

### 16) URL length assessment (UrlLengthAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Orange (cornerstone: red) | 6 (cornerstone: 3) | Slug too long | The slug for this page is a bit long, consider shortening it. |

### 17) URL stopwords assessment (UrlStopWordsAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Orange | 5 | URL contains stopwords | The slug for this page contains X stop words, consider removing them. |

### 18) Previously used keywords (PreviouslyUsedKeyword)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Red | 1 | Keyword has been used before more than 1 time | You've used this focus keyword X times before. It’s probably a good idea to read about why you should not use your focus keyword more than once. |
| Orange | 6 | Keyword has been used before 1 time | You've used this focus keyword once before. It’s probably a good idea to read about why you should not use your focus keyword more than once. |
| Green | 9 | Keyword hasn't been used before | You've never used this focus keyword before, very good. |

### 19) Taxonomy text length (for taxonomy pages) (TaxonomyTextLengthAssessment)

|Bullet| Score | Criterion | Feedback |
|------|------|---------|-------------|
| Red | -20 | Between 0 and 50 | The text contains X words. This is far below the recommended minimum of X words. Add more content that is relevant for the topic. |
| Red | -10 | Between 50 and 100 words | The text contains X words. This is below the recommended minimum of X words. Add more content that is relevant for the topic. |
| Red | 5 | Between 100 and and 125 words | The text contains X words. This is below the recommended minimum of X words. Add more content that is relevant for the topic. |
| Orange | 7 | Between 125 and 150 words | The text contains X words. This is slightly below the recommended minimum of X words. Add a bit more copy. |
| Green | 9 | More than 150 words | The text contains X words. This is more than or equal to the recommended minimum of X words. |
