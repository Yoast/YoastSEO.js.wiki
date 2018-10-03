**Watch out: this content is outdated. Refer to the up-to-date pages on [Scoring readability analysis](https://github.com/Yoast/YoastSEO.js/wiki/Scoring-readability-analysis) and [Scoring SEO analysis](https://github.com/Yoast/YoastSEO.js/wiki/Scoring-SEO-analysis)**

==============

For ease of adding this on a PR.

```
### SEO analysis

#### IntroductionKeywordAssessment
- [ ] **Red 3** The focus keyword doesn't appear in the first paragraph of the copy. Make sure the topic is clear immediately.
- [ ] **Green 9**The focus keyword appears in the first paragraph of the copy.

#### KeyphraseLengthAssessment
- [ ] **Red -999** No focus keyword was set for this page. If you do not set a focus keyword, no score can be calculated.
- [ ] **Gray 0** The keyphrase is over 10 words, a keyphrase should be shorter.

#### KeywordDensityAssessment
- [ ] **Red -50** The exact-match keyword density is X which is way over the advised 2.5% maximum; the focus keyword was found X times.
- [ ] **Red -10** The exact-match keyword density is X which is over the advised 2.5% maximum; the focus keyword was found X times.
- [ ] **Red 4** The exact-match keyword density is X, which is too low; the focus keyword was found 0 times.
- [ ] **Red 4** The exact-match keyword density is X, which is too low; the focus keyword was found X times.
- [ ] **Green 9** The exact-match keyword density is X, which is great. the focus keyword was found X times.

#### KeywordStopWordsAssessment
- [ ] **Gray 0** The focus keyword contains X stop words. This may or may not be wise depending on the circumstances. Learn more about the stop words.

#### MetaDescriptionKeywordAssessment
- [ ] **Red 3** A meta description has been specified, but it does not contain the focus keyword.
- [ ] **Green 9** The meta description contains the focus keyword.

#### MetaDescriptionLengthAssessment
The scores after the `/` are with cornerstone content enabled.
- [ ] **Red 1** No meta description has been specified. Search engines will display copy from the page instead.
- [ ] **Orange 6 / Red 3** The meta description is under X characters long. However, up to X characters are available.
- [ ] **Orange 6 / Red 3** The meta description is over X characters. Reducing the length will ensure the entire description will be visible.
- [ ] **Green 9** The meta description has a nice length.

#### SubHeadingsKeywordAssessment
The scores after the `/` are with cornerstone content enabled.
- [ ] **Orange 6 / Red 3** You have not used the focus keyword in any subheading (such as an H2) in your copy.
- [ ] **Green 9 / Orange 6** The focus keyword appears in X (out of X) subheadings in your copy.
- [ ] **Green 9** The focus keyword appears in X (out of X) subheadings in your copy.

#### TextCompetingLinksAssessment
- [ ] **Red 2** You're linking to another page with the focus keyword you want this page to rank for. Consider changing that if you truly want this page to rank.

#### TextImagesAssessment
- [ ] **Red 3** No images appear in this page, consider adding some as appropriate.
- [ ] **Orange 6 / Red 3** The images on this page do not have alt attributes containing the focus keyword.
- [ ] **Orange 6 / Red 3** `N.B. only without a focus keyword` The images on this page contain alt attributes.
- [ ] **Orange 6 / Red 3** The images on this page are missing alt attributes.
- [ ] **Green 9** The images on this page contain alt attributes with the focus keyword.

#### TextLengthAssessment
The scores after the `/` are with cornerstone content enabled.
- [ ] **Red -20** The text contains X words. This is far below the recommended minimum of 300 words. Add more content that is relevant for the topic.
- [ ] **Red -10 / Red -20** The text contains X words. This is far below the recommended minimum of 300 words. Add more content that is relevant for the topic.
- [ ] **Red 3 / Red -20** The text contains X words. This is below the recommended minimum of 300 words. Add more content that is relevant for the topic.
- [ ] **Orange 6** The text contains X words. This is slightly below the recommended minimum of 300 words. Add a bit more copy.
- [ ] **Green 9** The text contains X words. This is more than or equal to the recommended minimum of 300 words.

#### OutboundLinksAssessment
The scores after the `/` are with cornerstone content enabled.
- [ ] **Orange 6 / Red 3** No outbound links appear in this page, consider adding some as appropriate.
- [ ] **Orange 7** This page has X outbound link(s), all nofollowed.
- [ ] **Green 8** This page has X nofollowed outbound link(s) and X normal outbound link(s).
- [ ] **Green 9** This page has X outbound link(s).

#### InternalLinksAssessment
- [ ] **Red 3** No internal links appear in this page, consider adding some as appropriate.
- [ ] **Orange 7** This page has X internal link(s), all nofollowed.
- [ ] **Green 8** This page has X nofollowed internal link(s) and X normal internal link(s).
- [ ] **Green 9** This page has X internal link(s).

#### TitleKeywordAssessment
- [ ] **Red 2** The focus keyword X does not appear in the SEO title.
- [ ] **Orange 6** The SEO title contains the focus keyword, but it does not appear at the beginning; try and move it to the beginning.
- [ ] **Green 9** The SEO title contains the focus keyword, at the beginning which is considered to improve rankings.

#### PageTitleWidthAssesment
The scores after the `/` are with cornerstone content enabled.
- [ ] **Red 1** Please create an SEO title.
- [ ] **Red 3** The SEO title is wider than the viewable limit.
- [ ] **Orange 6 / Red 3** The SEO title is too short. Use the space to add keyword variations or create compelling call-to-action copy.
- [ ] **Green 9** The SEO title has a nice length.

#### UrlKeywordAssessment
The scores after the `/` are with cornerstone content enabled.
- [ ] **Orange 6 / Red 3** The focus keyword does not appear in the URL for this page. If you decide to rename the URL be sure to check the old URL 301 redirects to the new one!
- [ ] **Green 9** The focus keyword appears in the URL for this page.

#### UrlLengthAssessment
The scores after the `/` are with cornerstone content enabled.
- [ ] **Orange 6 / Red 3** The slug for this page is a bit long, consider shortening it.

#### UrlStopWordsAssessment
- [ ] **Orange 5** The slug for this page contains X stop words, consider removing them.

#### PreviouslyUsedKeyword
- [ ] **Red 1** You've used this focus keyword X times before. It’s probably a good idea to read about why you should not use your focus keyword more than once.
- [ ] **Orange 6** You've used this focus keyword once before. It’s probably a good idea to read about why you should not use your focus keyword more than once.
- [ ] **Green 9** You've never used this focus keyword before, very good.

#### TaxonomyTextLengthAssessment
- [ ] **Red -20** The text contains X words. This is far below the recommended minimum of X words. Add more content that is relevant for the topic.
- [ ] **Red -10** The text contains X words. This is below the recommended minimum of X words. Add more content that is relevant for the topic.
- [ ] **Red 5** The text contains X words. This is below the recommended minimum of X words. Add more content that is relevant for the topic.
- [ ] **Orange 7** The text contains X words. This is slightly below the recommended minimum of X words. Add a bit more copy.
- [ ] **Green 9** The text contains X words. This is more than or equal to the recommended minimum of X words.



### Readability analysis

#### SubheadingsDistributionTooLong
- [ ] **Red 2** You are not using any subheadings, although your text is rather long. Try and add some subheadings.
- [ ] **Red 3** X sections of your text are longer than X words and are not separated by any subheadings. Add subheadings to improve readability.
- [ ] **Orange 6** X sections of your text are longer than X words and are not separated by any subheadings. Add subheadings to improve readability.
- [ ] **Green 9** You are not using anysubheadings, but your text is short enough and probably doesn't need them.
- [ ] **Green 9** Great job with using subheadings!

#### ParagraphLengthAssessment
- [ ] **Red 3** X of the paragraphs contain more than the recommended maximum of X words. Are you sure all information within each of these paragraphs is about the same topic, and therefore belongs in a single paragraph?
- [ ] **Orange 6** X of the paragraphs contain more than the recommended maximum of X words. Are you sure all information within each of these paragraphs is about the same topic, and therefore belongs in a single paragraph?
- [ ] **Green 9** None of the paragraphs are too long, which is great.

#### SentenceLengthInTextAssessment
- [ ] **Red 3** X of the sentences contain more than X words, which is more than the recommended maximum of X. Try to shorten the sentences.
- [ ] **Orange 6** X of the sentences contain more than X words, which is more than the recommended maximum of X. Try to shorten the sentences.
- [ ] **Green 9** X of the sentences contain more than X words, which is less than or equal to the recommended maximum of X.

#### SentenceBeginningsAssessment
- [ ] **Red 3** The text contains X instances where X or more consecutive sentences start with the same word. Try to mix things up!

#### PassiveVoiceAssessment
- [ ] **Red 3** X of the sentences contain passive voice, which is more than the recommended maximum of 10%. Try to use their active counterparts.
- [ ] **Orange 6** X of the sentences contain passive voice, which is more than the recommended maximum of 10%. Try to use their active counterparts.
- [ ] **Green 9** X of the sentences contain passive voice which is less than or equal to the recommended maximum of 10%.

#### TransitionWordsAssessment
- [ ] **Red 3** X of the sentences contain a transition word or phrase, which is less than the recommended minimum of 30%.
- [ ] **Orange 6** X of the sentences contain a transition word or phrase, which is less than the recommended minimum of 30%.
- [ ] **Green 9** X of the sentences contain a transition word or phrase, which is great.

#### FleschReadingEaseAssessment
- [ ] **Red 3** The copy scores X in the Flesch Reading Ease test, which is considered very difficult to read. Try to make shorter sentences, using less difficult words to improve readability.
- [ ] **Red 3** The copy scores X in the Flesch Reading Ease test, which is considered difficult to read. Try to make shorter sentences, using less difficult words to improve readability.
- [ ] **Orange 6** The copy scores X in the Flesch Reading Ease test, which is considered fairly difficult to read. Try to make shorter sentences to improve readability.
- [ ] **Green 9** The copy scores X in the Flesch Reading Ease test, which is considered ok to read.
- [ ] **Green 9** The copy scores X in the Flesch Reading Ease test, which is considered fairly easy to read.
- [ ] **Green 9** The copy scores X in the Flesch Reading Ease test, which is considered easy to read.
- [ ] **Green 9** The copy scores X in the Flesch Reading Ease test, which is considered very easy to read.

#### TextPresenceAssessment
- [ ] **Red 3** You have far too little content, please add some content to enable a good analysis.
```
