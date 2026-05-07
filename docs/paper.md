## [**Natural language processing applications for low-resource languages (Pakrayet.al)**](https://www.cambridge.org/core/journals/natural-language-processing/article/natural-language-processing-applications-for-lowresource-languages/7D3DA31DB6C01B13C6B1F698D4495951)

### Methods used: {#methods-used .unnumbered}

- Traditional machine learning methods: HMM, CRF, SVM, etc.

- Deep learning methods: Long-Short-Term Memory (LSTM), Bi-Directional
  LSTM, RNN, Gated Recurrent Unit (GRU), encoder -decoder architecture,
  attention mechanisms

### NLP Tasks: {#nlp-tasks .unnumbered}

- PoS tagging, sentiment analysis, machine translation

### Importance: {#importance .unnumbered}

Very relevant paper, since it gives an extensive look at many methods
and their application in a low-resource context. It explains the
difficulties and relevance of low-resource language research well. This
includes cultural, inclusivity, practical benefits of this area.

Several examples are given for effective use of an array of methods.
Such a survey paper can reveal findings, that can only be made through
looking at many examples of different low-resource language contexts and
comparing solutions used.

### Summary: {#summary .unnumbered}

This survey paper reviews the methods that can be applied to elevate
low-resource languages to the level of high-resource ones. It details
many methods that help close this gap between the two. Pakray et. al
also highlights that model architecture might not always be the problem,
data scarcity is. This means that switching from simpler models to more
complex or advanced ones has less impact on performance than data does.

In the future of the project this could be relevant as the models
implemented may only improve until a certain point, when a more
comprehensive corpora would be the only solution to upgrade it further.
Data-centric solutions are shown to be very important. Time invested in
crowdsourcing, web scraping, corpus building, data augmentation and
other data engineering methods are found to be crucial and maybe the
most impactful these are the most impactful on low-resource NLP results.

Rules-based approaches and simpler algorithms could also improve models,
as they can be tailored for the specific language more closely. This has
the downside of not being a universal solution for the low-resource
issue and being significantly more labour-intensive.

### Key findings: {#key-findings .unnumbered}

- They find that there is no universal method that works for all
  languages, cross-lingual transfer is very effective, but it can still
  fail. Transfer learning is still found to be very effective in most
  cases, but it is more relevant in machine-translation, sentiment
  analysis and NER. It is less so in the case of PoS tagging and
  morphological analysis

- Data engineering, and data gathering methods are highly impactful in
  low-resource contexts

- Since model and architecture tuning is found to be less impactful,
  simpler traditional methods may be applied effectively. Including
  grammar-based rules and morphological analysers.

- Hybrid solutions are found to be very impactful: a combination of
  rules based on linguistic knowledge and a machine learning model to
  improve the performance on the simpler aspects of the tasks. This is
  an especially useful approach for morphologically complex languages,
  if a sufficient amount of effective rules can be applied.

- Multimodal approaches (images, speech data) are found to strengthen
  otherwise hard to model features. This might be outside of the scope
  of the project but might be relevant later.

- Low-resource language NLP is most often limited to: PoS tagging,
  machine translation, sentiment analysis, question answering/dialogue
  systems. More advanced tasks are usually too hard, such as LLM
  integration, and more complex text analysis (Dependency parsing)

- Cultural nuance may be difficult to convey without more data and
  community involvement in high-quality annotation.

### Criticism: {#criticism .unnumbered}

The paper is quite hard to read and follow, because of the lack of
sections between the examples given for low-resource contexts.

### Relevant papers: {#relevant-papers .unnumbered}

- Chimalamarri, Sitaram & Jain (2020) - Morphological segmentation to
  improve cross-lingual word embeddings for low‑resource languages

- Goyal, Kumar & Sharma (2020) - Efficient neural machine translation
  for low‑resource languages via exploiting related languages

- Basisth et al. (2023) - POS tagger for code‑mixed Indian social media
  text

- Dhrubajyoti Pathak et al. (2023) - POS tagging for Bodo

- Baxi & Bhatt (2023) - Morphological analyzer for Gujarati.

- He Zhou & Kuebler (2023) - Cross‑lingual dependency parsing for
  script‑unique languages.

<hr style="border:2px solid black">
## [**Beyond Data Quantity: Key Factors Driving Performance in Multilingual Language Models (Bagheri Nezhad et al)**](https://aclanthology.org/2025.loreslm-1.18.pdf)

### Methods used: {#methods-used-1 .unnumbered}

- **Models:** Bloom, BloomZ, XGLM (multilingual LM that can generate and
  understand text in many languages)

- zero-shot, two-shot and few-shot learning

- cross-lingual transfer, multilingual representation learning

- They also discuss enesamble models: Random Forest, Gradient Boosting,
  XGBoost (eXtreme Gradient Boosting)

- and linear models: Support Vector Regression, Lasso regression

### NLP Tasks: {#nlp-tasks-1 .unnumbered}

- topic classification, machine translation

### Datasets {#datasets .unnumbered}

- SIB-200(TC), Flores-200 (MT)

### Methodology {#methodology .unnumbered}

They use 12 features to determine their impact on multilingual model
accuracy. Most aim to establish connections between languages.

- **Model features:** Model size, pretraining data %, tuning data amount
  and quality

- **Language features:** Language family, script type, token similarity

- **Geographic/cultural features:** physical proximity, country
  similarity (sociocultural similarities)

- **Resource features:** population, language vitality,
  support/research, resource level

### Importance: {#importance-1 .unnumbered}

Relevant paper, because it deals with finding the optimal languages
(based on 12 features) to use for cross-lingual transfer learning. It
also touches on pretraining, which in my project will be used as well. I
will employ multilingual models, or ones trained on related languages
This paper helps quantify how much of an impact a similar language can
have if it is used as pretraining for cross-lingual transfer, or in a
multilanguage model.

This paper provides another method to eliminate the resource issue: use
transfer learning from a different language; thus the only reason a
Gaelic dataset is needed is evaluation.

*Note: I found the structure of this paper excellent, it would be useful
to keep it in mind for writing my own publications. Especially, the
Methodology section and the sort of glossary of methods and features
explanation.*

### Summary: {#summary-1 .unnumbered}

This paper analyses the influence of many factors on multilingual model
performance for 204 languages. Using different regression models and
contrasting SHAP values, they find that features, such as token
similarity, model size, pretraining data size and quality, and
cultural/country similarity are the most impactful on model performance.
Surprisingly, population size, language vitality, digital support, and
resource amount are all less influential. Meaning that resource-related
characteristics of a language are not as important as expected, with the
caveat of limited training and testing data available. In multilingual
models these key features are proven to be much more important than the
data available for the target language.

### Key findings: {#key-findings-1 .unnumbered}

- Token similarity is the most important out of the features tested.
  This could be useful in other cross-lingual transfer approaches for
  low-resource contexts.

- Model size and pretraining data also matter a lot. But a model can
  still be accurate if lower amounts are used. Instruction tuning also
  has less impact, making pretraining even more important, tuning that
  should be a priority.

- Cultural similarity matters more then geographical distance. In our
  case Breton or Manx are more likely to be useful than English

- Resource related features had a surprisingly small impact on
  performance. Endangerment of a language, or digital support available,
  resourced-ness, and number of speakers had very little impact.
   "Overall, while resource-related features can influence the
  availability of datasets for training language models, their direct
  impact on model performance is limited " (page 232. of COLING 2025
  proceedings)

*Limitations:* The paper aimed for a comprehensive look at features and
methods, but they point out that their focus on a small number of model
architectures (Bloom, BloomZ, and XGLM) may hinder the conclusion that
all architectures are impacted the same way. They recommend future
experimentation on more architectures, different datasets, and feature
relations to further support their findings. SHAP values could also
overlook more complex relationships of features tested. Although the
datasets cover an array of languages, it could be argued that all
dialectal diversity is not explored.\
*Important note:* A key difference for my project is the tasks measured.
Since machine translation and topic classification may be better suited
for transfer learning and the use of multilingual architectures than
linguistic analysis. Such as PoS tagging, or NER, dependency parsing,
etc. This difference also needs further exploration in the literature
review.

### Contributions: {#contributions .unnumbered}

They provide empirical analysis of 204 languages using multiple models
and architectures as well as different tasks. Their experimentation is
driven by the many feature, this results in great findings that may be
applicable for many contexts. Many areas are explored thoroughly.
Slightly overlooked features such as token and country/cultural
similarity is also explored, this is a new perspective as well.

They also provide practical guidance for multilingual systems for future
researchers.

Contributions in terms of methodology, a combination of regression
algorithms and the SHAP values for analysing features.

### Evaluation/metrics: {#evaluationmetrics .unnumbered}

Multiple methods are used, since the study is very wide in terms of its
tasks: machine translation, text generation, topic classification.
Different evaluations are used to better fit for each area.

- TC: F1 score

- MT: sacreBLEU

- interpreting features described in methodology: SHAP values *this
  measures the marginal contribution of each feature towards the overall
  model performance.*

### Criticism: {#criticism-1 .unnumbered}

The features found in the paper may only be correlated and not the cause
of the performance differences for multilingual models. They find that
language similarity is correlated with performance, but it cannot be
determined if it is the cause. It could be argued, that it is a proxy of
some other connection, such as shared training data, or This is
important to keep in mind if a similar methodology is used in my
project.

The features selected are not necessarily real linguistic variables,
some of them such as geographical proximity point to a weak linguistic
link. If linguistic features are used, the selection process must be
based on linguistic features or with some computational processes in
mind.

### Possible experiments: {#possible-experiments .unnumbered}

This paper gives excellent reasons for the use of transfer learning, but
some experiments on Gaelic texts may assist these findings. Token
overlap measurements between Gàidhlig and Irish (or other Celtic
languages) or even English could give useful insight. It would help
determine, whether a shared tokenizer would be worth using. Other
similarity features may be explored from a linguistic point of view,
rather than the arbitrary selection used in the paper. Later on:
evaluation of a zero-shot or few-shot learning approach from an Irish
model, or the one that has the best token overlap.

### Relevant papers: {#relevant-papers-1 .unnumbered}

- Joshi et al. (2020) - The state and fate of linguistic diversity in
  NLP

- Pires et al. (2019) - How multilingual is multilingual BERT?

- Wu & Dredze (2019) - The Surprising Cross-Lingual Effectiveness of
  BERT

- Philippy et al. (2023) - Towards a Common Understanding of
  Contributing Factors for Cross-Lingual Transfer in Multilingual
  Language Models: A Review

<hr style="border:2px solid black">

## [**Developing embedding models for Scottish Gaelic (William Lamb, Mark Sinclair) 2016**](https://www.pure.ed.ac.uk/ws/portalfiles/portal/26492992/Developing_word_embedding_models_for_Gaelic.pdf)

### Methods used: {#methods-used-2 .unnumbered}

- *Models:* neural embeddings model based on Word2Vec-style; 3 models
  trained (CBOW, Skip-ngram, Structured skip-gram)

### NLP Tasks: {#nlp-tasks-2 .unnumbered}

- preprocessing: tokenisation, lemmatization, word-embeddings

- PoS tagging (syntax)

- semantic queries (finding nearest neighbours)

### Datasets {#datasets-1 .unnumbered}

- 5.8 million tokens used

- two versions: only tokenised; tokenised + lemmatised

### Methodology {#methodology-1 .unnumbered}

Collected raw Gaelic text, which was preprocessed and fed to the model
to train for word-embeddings. Evaluation was done in two ways, and long
discussion on the chosen methods is included.

- **Preprocessing:** tokenization and optional lemmatization

- *Evaluation:* PoS tagging metrics and semantic queries, such as
  nearest neighbour testing. A number of evaluation methods are
  discussed.

### Importance: {#importance-2 .unnumbered}

Very important paper, as a very recent advancement in Gàidhlig NLP. It
deals with word-embeddings and their use for improving PoS accuracy in a
low-resource language context. It demonstrates the feasibility and
effectiveness of this method. They use unsupervised methods to
circumvent the low-resource issue. This means they can use minimal
preprocessing of the raw text and zero annotation work, which would be
the most expensive part of such a project.

Great steps are mentioned for improving on their work, as well as the
application of the trained models and potential tools built upon their
ideas.

### Summary: {#summary-2 .unnumbered}

This paper examines whether modern NLP techniques such as unsupervised
learning and word-embeddings may be effectively implemented in a
low-resource language such as Scottish Gaelic. The authors have a
pragmatic approach; they explorer training on relatively small corpora
with no annotations. Instead of achieving state-of-the-art results they
aim to examine the feasibility and the effectiveness of a method
previously unused for Gàidhlig .

The language being rich morphologically combined with the lack of
resources is the issue presented. The paper explores multiple methods to
deal with this. The use the natural surface form of words to deal with
many forms, they also use a simplified lemmatized version of words
tokens.

They find that the representation of a language matters just as much as
the model itself. Lemmatised, simplified tokens will help the model
understand meaning better. However, this simplification of the input
also limits the grammatical detail and nuance to pass through training.
On the other hand preserving full word forms has the opposite effect of
keeping linguistic richness and making learning harder for a
low-resource context.

They find that even basic embedding models can lead to better results.
However, preprocessing and representation design can strongly impact how
the model learns, and how this can be used in future.

### Key findings: {#key-findings-2 .unnumbered}

- Data sparsity issue may be improved by using modern methods such as
  unsupervised learning. Outside of the box thinking is needed: in this
  method the lack of annotated data is completely avoided by not using
  any annotated data. Instead the only preprocessing applied is
  tokenisation and lemmatisation.

- Morphological complexity will make the resource issue even greater
  since more word form occurrences are needed to cover the possibilities
  of language sufficiently. This issue can be improved upon by
  simplifying the forms. Some sort of base form of the word must be used
  such as the lemma.\
  *Important note:* Other such methods need to be explored.

  - Using subword models: byte pair encoding/WordPiece, where the words
    are broken into smaller recurring units; character n-grams (like
    fastText), where words are represented as character substrings.

  - Stemming: this can be seen as a lighter way of lemmatization.
    Instead of the lemma, a truncated root is found, for example by
    cutting off the suffixes and prefixes. This can result in more
    variation than lemmatized form, but less than before.

  - Morphological tagging: splitting the word into features, such as
    lemma + case + tense + number.

  - Hybrid representation: combination of the surface form + lemma OR
    the word + subword features (such as the above case, tense,\...).
    This can address the limitations of the paper mentioned.

  - Morphemization: instead of the lemmas use the morphemes of words

*Limitations:* To avoid the morphology issue a trade-off is discovered
between using simplified forms and the surface forms. The first means in
easier learning, but the resulting model fails to understand the
grammatical complexity stemming from that being removed when the lemma
is used. The latter has the opposite problem, where the learning is
sacrificed to preserve the grammatical context, meaning the model will
need more data to generalise better for syntactic problems.  "In other
words, improving syntactic performance may be at the expense of semantic
performance \[\...\] "

The paper discusses evaluation metrics in detail and the lack of
standardised benchmarks in this area. The evaluation can only be
qualitative and not so rigorous.

### Contributions: {#contributions-1 .unnumbered}

The paper gives us the first Gaelic word embeddings and models based on
this technology. It also demonstrates that limited non-annotated corpora
can be used to implement such a method. Preprocessing and language
representation design choices are shown to be important.

A key contribution is the identification of the semantic-syntactic
trade-off while keeping and excluding morphologically complex word
forms. Lemmatized tokens are found to be better for semantic models, and
using surface forms works well for syntactic contexts.

### Evaluation/metrics: {#evaluationmetrics-1 .unnumbered}

The paper discusses a lack of benchmarks and the limited dataset, which
could be used. Downstream NLP tasks such as PoS tagging is used. Another
method is a manual semantic test of the neighbouring words. Neither is
rigorous enough; they are qualitative or only lightly quantitative in
nature.

- Syntactic evaluation: similarity of PoS tags with nearest neighbours.

- Semantic evaluation: manual inspection of nearest neighbours (Are the
  neighbouring words related in meaning or grammatical structure?)

### Criticism: {#criticism-2 .unnumbered}

The evaluation issue means that the paper may be seen as exploratory
work and needs further testing. The syntactic testing using PoS tags as
a proxy can also be an issue, since this shows an indirect measurement
for the models.

There is also no explicit handling of linguistic features, which can be
seen as a positive in a sense as well. Minimal hyperparameter discussion
and no other preprocessing is explored.

The lemmatization trade-off is discovered but not explored much deeper.

### Possible experiments: {#possible-experiments-1 .unnumbered}

This paper proposes a lot of possible future work. Different subword /
morphology-aware embeddings could be tested from the idea of the
lemmatisation. Including stemming, morphological tagging, hybrid
representations, subword models. These could hypothetically fix the
discovered syntactic-semantic trade-off. Contextual embeddings such as
using a transfer model (BERT-style) could also improve model performance
without the trade-off.

Evaluation methods in this area also need further improvements. Building
a word similarity or analogy dataset would make the evaluation more
qualitative. Further downstream tasks could be tested such as NER and
text classification in addition to the PoS tagging. Compiling all the
results and making comparisons between improvements in each area could
give a clearer idea of the results.

### Relevant papers: {#relevant-papers-2 .unnumbered}

- Chen et al. (2013) - The expressive power of word embeddings

- Firth (1957) - A synopsis of linguistic theory, 1930--1955

- Fonseca et al. (2015) - Evaluating word embeddings and a revised
  corpus for part-of-speech tagging in Portuguese

- Handler (2014) - An empirical study of semantic similarity in WordNet
  and Word2Vec

- Lin et al. (2015) - Unsupervised POS induction with word embeddings

- Ling et al. (2015) - Two/too simple adaptations of word2vec for syntax
  problems

<hr style="border:2px solid black">
## [**Using Resource-Rich Languages to Improve Morphological Analysis of Under-Resourced Languages (Peter Baumann, Janet Pierrehumbert) 2014**](https://aclanthology.org/www.mt-archive.info/10/LREC-2014-Baumann.pdf)


### Methods used: {#methods-used-3 .unnumbered}

- identify morphological patterns, specifically affixes: frequency
  analysis and productivity measures are used to extract them.

- Typological similarity and distributional patterns

- information retrieval, speech recognition, OOV (out of vocabulary)
  handling

- machine translation

- cross-lingual transfer

- multilingual models

### NLP Tasks: {#nlp-tasks-3 .unnumbered}

- Morphological analysis: suffix, prefix, and root identification

- weakly supervised learning. They use an external lexical source of
  English words

- lexical acquisition

### Methodology {#methodology-2 .unnumbered}

A corpus is gathered for the low-resource language, then recurring
substrings are identified, which are the candidate affixes. The
productivity of these is measured, and how often they are used.
Cross-lingual insights are used to filter them further, before final
results. The models are evaluated on the above productivity and
filtering. Some important evaluation metrics such recall and F1-score
are missing. Downstream task evaluation is also not done, most likely
manual evaluation is used outside of the precision scores.

Steps:

- Preprocessing: input target language word list (Tagalog or Zulu in
  this paper) and the English word list (frequency-filtered). Sort both
  by length descending, which is done to prevent partial/incorrect
  mathces

- Affix candidate extraction: for each target language (TL) word check
  for English word substrings. Split into prefix and suffix candidates.
  *Key note:* The paper assumes the the English loanwords would remain
  orthographically intact inside TL words. This can be explored in
  future work.

- 

### Importance: {#importance-3 .unnumbered}

This paper is more loosely related as it addresses the resource issue in
low-resource language, but only focuses on affix detection. It shows a
low-resource language model can be improved by bootstrapping a
high-resource language. In the paper they argue that since low-resource
languages most often appear in multilingual contexts and they borrow
from high-resource languages, the related context can be exploited. No
labelled data or parallel corpora is needed for these methods, and only
a small amount of raw text of the target language and simple English
word list is used. Meaning it is extremely low-cost, but this also leads
to slightly unreliable future use of the method, because of its limited
focus on affixes.

### Summary: {#summary-3 .unnumbered}

The paper introduces a weakly supervised morphological analysis method
for low-resource languages, which leverages English loanwords to
identify affixes. By detecting English substrings in target language
words and evaluating surrounding segments based on productivity-based
metrics, the technique is used to extract reliable morphological
features. The experiments on Tagalog and Zulu conclude that a small
corpora combined with a fairly simple English word list can yield a
valid affix list with perfect precision. One clear downside of the paper
is the heavy reliance on loan-words and the assumption that the target
language would keep the orthography of borrowed word while adding
affixes to it.

### Key findings: {#key-findings-3 .unnumbered}

- They produced a number of affixes for Tagalog(24 prefixes, 4 suffixes)
  and Zulu (57 prefixes, 9 suffixes) with 100% precision (they had no
  false positives).

- The paper introduces a method to effectively detect linguistically
  valid affixes in a low-resource language that uses English loanwords.

- They also detect English affixes, which shows mixed morphology
  code-switching in these languages.

- They find that low-resource and high-resource language relations may
  be leveraged in other creative ways. Their findings may be limited
  (only languages with lots of English loanwords that are affixed), but
  it shows an imaginative method can help improve morphological analysis
  and later improve NLP for low-resource languages.

*Limitations:* The method is very limited in its scope for low-resource
languages that have English loanwords that are also then affixed. And
they are additionally assumed to preserve their form after being
borrowed. This may mean that it can only be used effectively in very
limited number of languages. However, there is a phenomenon of
low-resource, endangered, or less-used languages, where they adopt an
over-reliance on loanwords from a high-resourced language - mainly
English, but can be one geographically related - words for modern terms,
such technological, scientific, and modern cultural terms. This also
means that the data used for this method may need to be relatively
domain-specific to work effectively. Such as, social media content,
where more modern terms may be used; or a biological paper/book where
English or Latin terms may be borrowed.

### Contributions: {#contributions-2 .unnumbered}

A number of linguistically valid affixes for Tagalog and Zulu and the
methodology for identifying affixes in similar low-resource languages.

The paper is deceptively simple, but it describes a pre-courser to
multi-lingual and transfer learning methodology, it bridges unsupervised
morphology and cross-lingual transfer. It uses a creative way to exploit
the connection between a low-resource and a high-resource language.

### Evaluation/metrics: {#evaluationmetrics-2 .unnumbered}

The authors only use precision to test their identified affixes. A
linguistic validation is also done against grammar books, and annotated
corpora.

This is a very limited evaluation scheme and a 100% precision score can
be deceptive; there are many metrics that could have been used, such as
recall, F1-score, boundary accuracy, segmentation quality, and many
others to further prove that the method is effective. In addition, no
downstream NLP tasks are tested, which also shows that the results of
the paper may not be as impressive or useful for the scientific
community as they seem.

### Criticism: {#criticism-3 .unnumbered}

As mentioned many times above the paper assumes too much about the
target low-resource language used and the results are not evaluated
effectively to prove the proposed method's reliability.

### Possible experiments: {#possible-experiments-2 .unnumbered}

Since the paper does not evaluate their findings very effectively, many
more possibilities for this remain open:

- recall, F1-score

- downstream evaluation: PoS tagging and other NLP tasks

For my study, the findings are still intriguing, since some Gàidhlig
texts may also rely heavily on borrowing modern English words. However,
Gàidhlig is not as concatenative as Tagalog or Zulu in its morphology,
in some cases it still may help analyse the language in a different way.
The proposed method also shows that creative methods may be used to
solve low resource issues, and this needs to be kept in mind for future
work: *A more creative and language specific solution may be a lot more
effective when the necessary resources are not available.* This has many
downsides of course, such as making the solution non-universal or even
very limited.\
Some other things to consider:

- testing English word-embeddings instead of the words themselves, this
  could open up the scope to languages where orthographical changes
  occur when a loanword is in its grammatical context.

- detect code-switching in Gàidhlig texts: if there are many English
  words then a method similar to the proposed may be implemented.

### Relevant papers: {#relevant-papers-3 .unnumbered}

- John Goldsmith (2001) - Unsupervised Learning of the Morphology of a
  Natural Language

- Mathias Creutz & Krista Lagus (2007) - Morfessor

- Bernhard, Delphine. (2006) - Unsupervised morphological segmentation
  based on

- Dasgupta, Sajib and Ng, Vincent. (2007) - High-performance,
  language-independent morphological segmentation.

<hr style="border:2px solid black">
## [**FST Morphology for the Endangered Skolt Sami Language (2020)**](https://aclanthology.org/2020.sltu-1.35.pdf)

### Methods used: {#methods-used-4 .unnumbered}

- *Models:* Finite state Transducers (FSTs) - Maps input sequences to
  output sequences. Acts as a translator/transducer in between.

### NLP Tasks: {#nlp-tasks-4 .unnumbered}

- morphological analysis: from words to features

- morphological generation: from features to words

- downstream tasks: spell checking, language learning tools, dictionary
  lookup systems, corpus annotation.

### Datasets {#datasets-2 .unnumbered}

- 5.8 million tokens used

- two versions: only tokenised; tokenised + lemmatised

### Methodology {#methodology-3 .unnumbered}

- rules-based morphology modeling

- Two-level morphology

- multi-character symbols: represent stem variation compactly. Different
  vowels shown: swiaum = swim, swam, swum.

- Pipeline is built to be reusable for future researchers:

### Importance: {#importance-4 .unnumbered}

Very relevant paper, since it discusses an endangered language: Skolt
Sami. Morphology is the focus, and they demonstrate doing NLP without
any large datasets. They show that morphological understanding and
modelling for these features and grammatical structures can overcome the
lack of data in morphologically complex low-resource languages.

### Summary: {#summary-4 .unnumbered}

This paper presents the development of a large-scale finite-state
morphological analyser and generator for Skolt Sami, an endangered
Uralic language with extremely rich and complex morphology. The authors
situate their work within the broader challenge of doing NLP for
languages with very limited data, arguing that in such settings,
rule-based approaches remain not only viable but necessary. Using
Helsinki Finite-State Technology within the GiellaLT framework, they
construct a system that integrates lexical information, inflectional
paradigms, and detailed morphophonological rules.

A central focus of the work is handling the intricate interaction
between morphology and phonology in Skolt Sami, including vowel and
consonant quantity variation, stem alternations, and palatalization. To
address this, the system combines traditional lexicon-based FST design
with a two-level morphology approach inspired by Kimmo Koskenniemi, and
introduces "triggers" as a mechanism to control morphophonological
transformations. The development process is tightly coupled with
linguistic analysis, relying on grammars, dictionaries, and language
expertise rather than large corpora.

The resulting transducer achieves broad coverage, including over 30,000
lemmas and millions of generated word forms across nouns, verbs, and
adjectives. Beyond analysis and generation, the system is designed to
support a range of downstream applications such as spell checking,
dictionary tools, and language learning resources. The paper ultimately
positions this work not just as a technical contribution, but as part of
a larger effort toward language documentation and revitalisation,
demonstrating how computational tools can be built even in extremely
low-resource conditions.

### Key findings: {#key-findings-4 .unnumbered}

- They find that FST remain highly effective for low-resource languages

- Skolt Sami requires: multiple stems per word (up to 10+)

- Morphology is: non-concatenative + phonologically complex

- Trigger-based modelling: can enable both correct and incorrect form
  generation

- Reusability across languages is feasible but non-trivial

### Contributions: {#contributions-3 .unnumbered}

- Resources: large morphological lexicon for Skolt Sami

- Methodological: how to adopt FST effectively for a low-resource
  language

- practical impact : future work in education and reusable pipeline

### Evaluation/metrics: {#evaluationmetrics-3 .unnumbered}

They used non-typical evaluation metrics. In future these could be
expended on.

- Lexical coverage: 30 000 lemmas

- Paradigm coverage: 148 inflections found

- Generated forms:  2.3 million

### Criticism: {#criticism-4 .unnumbered}

While the paper makes a strong case for FST-based approaches in
low-resource settings, it falls short in terms of empirical evaluation
by contemporary NLP standards. Instead of providing quantitative metrics
such as accuracy, precision, or recall, the authors rely primarily on
coverage statistics, such as the number of lemmas and generated forms.

Another limitation is the heavy reliance on manual linguistic effort.
The construction of the analyser requires detailed expert knowledge of
Skolt Sami morphology and phonology, as well as significant engineering
work to encode paradigms, triggers, and rules. This raises questions
about scalability and reproducibility, particularly for other endangered
languages that may lack sufficient linguistic documentation or expert
involvement.

The system itself is also quite complex, combining multiple layers of
abstraction such as continuation lexica, multi-character symbols, and
ordered triggers. While this allows the model to capture subtle
linguistic phenomena, it may also make the system difficult to maintain,
extend, or debug, especially for new contributors. In addition, although
the paper briefly discusses statistical and neural approaches, it does
not provide any direct comparison or hybrid experimentation, which would
have strengthened its relevance to current NLP research.

### Possible experiments: {#possible-experiments-3 .unnumbered}

- Mini FST for Gaelic

- Inject FST features into transformer models for Gaelic.

- Transfer learning tests from Irish. OR morphologically complex
  languages such as Finnish, Sami, Hungarian.

- Developing a hybrid system with FST (rules-based approach) and neural
  model. This could be done where the FST is used to generate candidate
  features or grammatical rules, and then the neural network is used to
  rank them and find the best ones to implement.

- Data augmentation: use FST to generate synthectic corpora for training
  and testing.

- Error analysis of FST: are there paradigms that are harder than
  others?

### Relevant papers: {#relevant-papers-4 .unnumbered}

- Uí Dhonnchadha et al. (FST Irish morphology)

- Fransen (2020) Old Irish verbs

- Kann & Schütze (2016)

- Finnish Omorfi (Pirinen et al.)

<hr style="border:2px solid black">

## [**Automatic Language Identification of Celtic Texts (Dovbnia & Wróblewska 2022)**](https://arxiv.org/pdf/2203.04831)

### Methods used: {#methods-used-5 .unnumbered}

- Language identification, related low-resource languages

- *Models:* Supervised learning, semi-supervised learning, SVM (Support
  Vector Machine), Dense Neural Networks (DNN), Convolutional Neural
  Network (CNN)

- *Traditional statistics:* clustering, autoencoder, topic modelling
  methods, n-grams

- Feature representation learning: it's objective is to transform raw
  input data into a representation which makes it easier to extract
  important information such as usual word forms and underlying rules of
  the language. An example is vector representations when using word
  embeddings.

### NLP Tasks: {#nlp-tasks-5 .unnumbered}

- language classification

### Datasets {#datasets-3 .unnumbered}

- Using Irish, Scottish, Welsh + English texts

- $\sim$10K total sentences

- Some preprocessing is done: lowercasing, sentence splitting, removal
  of punctuation, digits, and symbols

Sources:

- *Irish:* text through historical texts acquired through web-scraping
  and then split to sentences, English text was cut out using a FastText
  model to detect it.

- *Scottish Gaelic:* text was from an annotated corpus[^1], had to be
  scraped and split on sentences. Code-mixed text was filtered out.

- *Welsh:* Most limited data available publically; needed to use 3
  sources which were then combined. Raw text from a previous research
  paper, a dataset of welsh phrases, and historical texts. Sentencising
  and FastText annotations were applied like with the Irish data.

- *English:* A reduced version of the British National Corpus was used.

### Methodology {#methodology-4 .unnumbered}

They tested many different unsupervised learning approaches to extract
features that can then be used for the classification issue (with
supervised learning) of Language Identification. They built a pipeline
to utilise this semi-supervised combination. The underlying patterns of
the language would be identified through feature extraction
(transforming the dataset into representations). The resulting
structural information could be used as the features for the
classification models, in this case: a support vector machine (SVM), a
dense neural network (DNN), and a convolutional neural network (CNN).

They performed some preprocessing on the texts as shown in the dataset
section. They removed punctuation, symbols, and digits; as well as
applying lowercasing and sentence splitting. (80-20 train-test split).

**Important take-away:** To address data scarcity head-on they used a
semi-supervised pipeline where unsupervised models are used to extract
additional feature representations. These include clustering methods
like k-means and Gaussian mixtures, variational autoencoders, and topic
modelling using Latent Dirichlet Allocation. The outputs are then
combined with n-gram features and used as input for classifier models.
They simulated data issues even more, because they evaluated both on the
full dataset and using a reduced labelled subset as well (only 30%
labelled data).

### Importance: {#importance-5 .unnumbered}

This paper is very relevant since it deals with low-resource languages,
specifically Celtic languages in NLP. The paper focuses on a solution
for language identification problems for related languages, especially
in low-resource settings. They avoid the resource issues by using a
semi-supervised approach opposing the traditionally purely supervised
learning methods. They see the latter as less practical since it
requires high amounts of data to work efficiently; they opt for using
unsupervised learning to extract hidden features of the languages which
are then used by the supervised models. They find the approach to result
in a minimal drop in performance in low-resource settings. They show
that unsupervised learning can compensate for lack of labelled data by
providing additional structure to the feature space. The use of
unlabelled data is especially relevant for Scottish Gaelic since
annotated data is very scarce, but raw texts could be extracted from
many online sources.

### Summary: {#summary-5 .unnumbered}

The paper develops a language identification system for Celtic languages
by combining traditional n-gram features with representations derived
from unsupervised models. A new dataset is constructed to support the
task, and multiple classifiers are evaluated. The results show that
character n-grams remain highly effective, but that augmenting them with
features from clustering, autoencoders, or topic models can improve
performance, particularly in challenging cases and when labelled data is
limited. The study ultimately demonstrates that semi-supervised feature
learning can help maintain high classification accuracy even under data
constraints.

### Key findings: {#key-findings-5 .unnumbered}

- They find that character n-grams are a great baseline for language
  identification in combination of a neural network.

- SVMs are found to be performing worse then dense neural networks

- CNNs work particularly well with raw character input.

- Unsupervised features on their own are found to be very ineffective,
  but in combination with n-gram features they improve performance
  immensely. **Unsupervised features appear to capture complementary
  structure that the n-grams alone can not fully represent.**

- Unsupervised features improve performance when combined with n-grams:
  especially useful for hard classification issues like Irish vs
  Scottish Gaelic and when the labelled data is limited.

- The unsupervised features seem to be most effective when used in a
  low-resource scenario. The model is kept robust and high performance
  is maintained with the help of these features. With using 30% labelled
  data, the performance drop was minimal.

- Best model: Dense NN in combination with n-grams and the optional
  unsupervised features. 98% F1-score and 97% MCC (Matthews Correlation
  Coefficient)

### Contributions: {#contributions-4 .unnumbered}

- Collected and slightly cleaned dataset of Irish, Scottish, Welsh and
  English

- Methodology for language identification of Celtic languages

- Experiments on different unsupervised methods used for feature
  extraction

- Experiments with limited datasets: solutions for low-resource
  languages as a whole in the language identification area.

### Evaluation/metrics: {#evaluationmetrics-4 .unnumbered}

- Accuracy, F1 score.

- Interestingly they used Matthews Correlation Coefficient.
  They justify it based on the dataset being unbalanced. This metric
  incorporates all quadrants of the truth matrix as opposed to the
  accuracy recall or other traditional measurements, and it can be more
  effective for certain datasets than the
  F1-score.
  The correlation between the model's predictions and the actual labels.

  $$\begin{equation}
  F1 = \frac{2*Precision*Recall}{Precision+Recall} = \frac{2TP}{2TP+FP+FN}
  \end{equation}$$

  $$\begin{equation}
      MCC = \frac{TP * TN - FP * FN}{\sqrt{(TP+FP)(TP+FN)(TN+FP)(TN+FN)}}
  \end{equation}$$

- MCC is used for binary classification issues, such as sentiment
  analysis or spam detection. It is used to balance out biased datasets.
  Unlike the F1 score, MCC takes True Negatives into account as well.
  The measurement is between -1 and 1.

### Criticism: {#criticism-5 .unnumbered}

- No cross-validation implemented, which could make the results more
  robust.

- There could be a lot of inconsistencies between database quality,
  which they also touch on but do not address. This could be
  inconsistencies between languages and between the individual sources
  as well.

- The generated features can be difficult to interpret, and it is not
  demonstrated that the models truly learn these features and their
  results are influenced by them in a meaningful way.

- No deeper linguistic analysis is used in determining the features.
  They only use unsupervised learning to extract them, which could be
  fine tuned to be semi-supervised, where the linguistics are considered
  and the features are chosen or filtered. This could hypothetically
  result in better performance.

### Possible experiments: {#possible-experiments-4 .unnumbered}

- The best models use n-grams, it could be interesting to replace them
  with modern embedding approaches: XLM-R, mBERT. Experiments between
  the contextual more complex embeddings and n-grams.

- Linguistically informed features: fine tune the extracted features
  based on language rules could result in better results, with the
  downside of higher development cost.

- Variation on the amount of labelled data: They only test the 30%
  reduced labelled set. Comparison of other sets like: 10%, 20%, 50%,
  80%, 100%.

### Relevant papers: {#relevant-papers-5 .unnumbered}

- He et al. (2018) - Uyghur vs Kazakh

- Ács et al (2015) - A Two-level Classifier for Discriminating Similar
  Languages

- Source: University of Glasgow. [Corpas na
  gàidhlig](https://dasg.ac.uk/), digital archive of Scottish Gaelic.
  corpus/.

<hr style="border:2px solid black">
## [**Neural Models for Predicting Celtic Mutations(Scanell 2020)**](https://aclanthology.org/2020.sltu-1.1.pdf)

### Methods used: {#methods-used-6 .unnumbered}

- Character level LSTM (Long-Short Term Memory)

- BiLSTM (Bidirectional LSTM): Recurrent Neural Network (RNN) used for
  sequential data such as text classification.

- Embeddings: character- and token level.

### Datasets {#datasets-4 .unnumbered}

- Large corpora through web-crawling for Irish and Scottish Gaelic.

- They used both clean and noisy test data.

### Methodology {#methodology-5 .unnumbered}

They aim to automatically generate labels via rule-based demutation in
four common grammatical mutations in Celtic languages. The labels used
are lenition, t-prothesis, h-prothesis, eclipsis, no mutation. This is
done to avoid the need for manual annotation.

The **demutation:** Using rule-based transformations derived from
orthographic patterns. The labels are then given to each, based on which
transformation achieved the best demutated form.

The **models** are designed to predict the token mutation given the
demutated form and the context to the left of the word. Several
baselines are used to establish strong comparisons points, such as label
priors, character based heuristics, n-gram models (up-to trigrams).

Three **neural architectures** are proposed:

- character-level LSTM using the information from prior character
  sequences.

- trigram-based model, which uses token embeddings and character-level
  BiLSTM representations, using sequences both before and after.

- token-level LSTM with longer embedding contexts (using longer context
  windows) combined with character-aware embeddings

### Importance: {#importance-6 .unnumbered}

The paper addresses a highly specific but crucial linguistic
phenomenon - initial mutations - which are pervasive in Celtic
languages and essential for grammatical correctness. Unlike many NLP
approaches that treat language as largely surface-level sequences, this
work highlights the importance of modelling deeper morphophonological
processes that are tightly linked to syntax and semantics.

Its importance lies in demonstrating that incorporating
language-specific structure can yield measurable improvements over
generic models. This is particularly relevant in the context of
low-resource languages, where purely data-driven approaches may struggle
to capture subtle grammatical patterns. Furthermore, by showing that
mutation prediction can be learned effectively from raw text, the paper
provides a scalable solution that avoids the need for expensive
linguistic annotation.

The work also has practical implications, as it directly supports
applications such as grammatical error detection and improved language
modelling. More broadly, it contributes to the argument that
linguistically informed modelling remains valuable even in the era of
neural NLP.

### Summary: {#summary-6 .unnumbered}

The paper presents neural network models for predicting initial
mutations in Irish and Scottish Gaelic, a common grammatical phenomenon
involving systematic changes to the beginnings of words. Using a
rule-based  "demutation process ", the authors generate large labelled
datasets from raw corpora and train several neural architectures to
predict mutation types based on context. The results show that neural
models significantly outperform traditional n-gram results, achieving
very low loss, which confirms that mutations are highly predictable from
context.

The authors further demonstrate practical applications of these models,
including grammatical error detection - where the model achieves strong
precision and recall - and language modelling, where factoring out
mutations leads to improved perplexity. Overall, the study shows that
mutation prediction is both learnable and useful for downstream NLP
tasks.

### Key findings: {#key-findings-6 .unnumbered}

- Mutations are highly predictable from context

- Their best model is a combination of LSTM and character-level BiLSTM

- They show that character-level information and context matters greatly

- The models generalise well

- They show that their findings can be applied in different ways: high
  precision grammar error detection on real-life scenarios (twitter
  data); language modelling, where the integration is shown to have
  increased perplexity ($\sim$ 5%)

### Contributions: {#contributions-5 .unnumbered}

- Neural approach to mutation prediction, the combination of LSTM and
  BiLSTM approach, is a step beyond less robust rules-based only
  implementations

- Defines new demutation function and mutation label function.

- They propose a new approach of framing the mutation prediction as a
  five class classification problem

- Shows the mutations are predictable since the models produce very low
  loss results ($\sim$ 0.05-0.07)

- Introduce embeddings to represent grammatical structure: grammatical
  gender, phonological classes, mutation compatibility

- Irish grammar checking application of findings: high results
  (precision, recall, F-score). They used it to detect mutation errors.

- Language modelling application: integrate mutation prediction into
  modelling, which improves the perplexity compared to baseline. Showing
  that their linguistic decomposition could improve statistical
  modelling.

### Evaluation/metrics: {#evaluationmetrics-5 .unnumbered}

- log loss a.k.a cross-entropy loss (bits per token) is used for all
  models to better reflect on the probabilistic nature of the work. This
  could be a limitation of the work, need more downstream tasks or
  different metrics evaluated, because the results are hard to compare
  with other models.

- Uses traditional metrics (Precision, recall f-score) for grammar error
  detection application.

- The model predicts the probability of each mutation class for a given
  token. The higher probability given to the correct answer the more
  confident the model is. This confidence is show with the cross-entropy
  loss

**Cross-entropy loss:** A sequence of tokens is represented as:
$w_1, w_2, \dots , w_n$ and each token has a demutated form:
$\sigma(w_i)$ and a mutation label $\mu(w_i)$. The log loss function 
penalises wrong confident predictions the
most, the perfect prediction would show 0 bits/token where it gives the
right answer with 100% confidence.

**Perplexity:** A measure of how "surprised" a model is
by the results. If it predicts the next token/word very confidently
(high probability) and correctly that will show low perplexity. If it is
either unsure or wrong often in its predictions it will be given a high
score. The former definition using cross entropy is:
$PPL = 2^{h(P, T)}, \text{where cross-entropy is:}$

$$\begin{equation}
 \label{eq:loglossDef}
h(P,T)= -\frac{1}{N} \sum_{i=1}^{N} \log_2 P(w_i\mid w_1, \dots, w_{i-1})
\end{equation}$$

$$\begin{equation}
 \label{eq:loglossSpecial}
\Lambda = -\frac{1}{N} \sum_{i=1}^{N} \log_2 P(\mu(w_i)\mid \sigma(w_1), \dots, \sigma(w_i))
\end{equation}$$

$$\begin{equation}
\label{eq:prob}
P(m \mid \sigma(w_1), \dots, \sigma(w_k))
\end{equation}$$

$$\begin{equation}
\label{eq:perplexity}
\mathrm{PPL} = 2^{h(P, T)} = \left( \prod_{i=1}^{N} P(w_i \mid w_1, \dots, w_{i-1}) \right)^{-\frac{1}{N}}
\end{equation}$$

### Criticism: {#criticism-6 .unnumbered}

- The rule-based demutation can introduce too much label noise

- The models could miss important information because they only use the
  context left of the tokens. This design choice is made, since the
  initial mutations of words in Celtic languages is influenced by the
  preceding words; however exploration of the impact of following word
  context could improve results in certain problem areas such as grammar
  checking applications, which are explore explore.

- The evaluation focuses on log loss and perplexity, which is hard to
  interpret or compare with other models and performance. Downstream
  tasks could be explored for more robust results.

- modern representation architectures could be explored (BERT).

- The linguistic consideration for making the rules is limited, since it
  ignores syntax, semantics, and more complex grammatical structures.
  But, this is expected, since if the languages needed to be fully
  modelled the development costs of the project would increase
  significantly, and the performance may not match this scale.

### Possible experiments: {#possible-experiments-5 .unnumbered}

- Exploration of wider context: not just left of the token/character

- Transformer models could also increase the context window

- Transfer learning from Irish to Gaelic using their grammatical
  similarities

- Hybrid models to truly incorporate linguistic features. Using the
  proposed Neural network structure with further rule-based features to
  increase the model's linguistic knowledge. This could then be used to
  train for downstream NLP tasks, such as PoS tagging, syntax detection.

### Relevant papers: {#relevant-papers-6 .unnumbered}

- Judge et al (2012) - The Irish Language in the Digital Age / An
  Ghaeilge sa Re Dhigiteach ´.

- Evas et al (2013). The Welsh Language in the Digital Age / Y Gymraeg
  yn yr Oes Ddigidol.

<hr style="border:2px solid black">
## [**GaelEval: Benchmarking LLM Performance for Scottish Gaelic (Peter Devine et al 2026)**](https://arxiv.org/pdf/2604.02135)

### Methods used: {#methods-used-7 .unnumbered}

- Benchmarking of LLMs

- Machine translation

- MCQA (multiple choice question answering)

- Cultural question answering

- Zero-shot prompting of LLMs

### NLP Tasks: {#nlp-tasks-6 .unnumbered}

- MT, Benchmarking and evaluation techniques and a lot of thoughts on
  evaluation design. LLMs design and prompting.

- Morphosyntactic competence

- Cultural and contextual understanding

- Broader implications: multilingual evaluation, low-resource language
  modelling, cross-lingual transfer, prompting effects, generated
  corpora

### Datasets {#datasets-5 .unnumbered}

- The questions are created by experts and generated via GPT 5.2. This
  is filtered by  "answerability " and to exclude some that showed
  dialectical differences.

- For the translation task they used a scraped corpus and cleaned
  podcast transcripts both parallel English + Gaelic.

### Methodology {#methodology-6 .unnumbered}

Benchmark design methodology. This is the core contribution of the paper
as well.

- Multi-dimensional evaluation (3 tasks are used):

  - Morphosyntactic MCQA (Multiple choice question answering), which is
    expert-designed

  - Translation, using parallel corpus of English-Gàidhlig and filtering

  - Cultural Q&A, 1087 questions produced from pedagogical content by
    fluent speakers.

- Human baseline collection: 30 fluent speakers are used to set this up,
  online MCQ evaluation. Filtering and dialect correction is applied to
  remove some answers, which may throw off the results.

- LLMs used for testing: 19 models (some open and some proprietary via
  OpenAI, Anthropic, Google AI Studio and Together AI), which were
  tested with zero-shot prompting. They made sure the possible answers
  included only one unambiguous right choice and that the answer would
  need to be given based on grammatical and not lexical knowledge.

- Two prompting conditions were tested: Gaelic and English system
  prompts

- Evaluation

  - Single-turn inference: a model uses a single prompt giving one
    complete response without any back and forth conversation or using
    memory of previous interactions. Very important to make sure the
    results are fair.

  - Retry handling: if an API failure occurs the models are tested
    again.

  - For the MT standard metrics are used: BLEU, sacreBLEU, chrF
    (character-level F-score)

  - For the question answering tasks they used accuracy (percentage of
    answers that were both correct and used the required JSON schema)

### Importance: {#importance-7 .unnumbered}

This is a very recent paper, introducing the first relatively
comprehensive evaluation benchmark system for Scottish Gaelic in large
language models. It addresses the gap in evaluation tools for
benchmarking low-resource language models beyond the standard
translation-only evaluation. They use a human baseline of 30
participants, which can be used to compare the results of the LLMs.
Using these baselines gives better context to the model results.

They importantly find that LLMs can outperform humans in linguistic
tasks. They show that the models perform exceptionally well in
structured grammar tasks, but are weaker in idiomatic and cultural
tasks.

The paper also contributes to the larger context of low-resource NLP.
They discuss how minority languages are often excluded from
technological advancements and without the proper evaluation methods,
they will further fall behind majority languages. They highlight the
need for language-specific and culturally informed evaluation to
appropriately test under-represented languages in LLMs.

**Important take-away:** Structure-wise the paper is very well made. The
introductory sections, especially *Related work* is well made.

### Summary: {#summary-7 .unnumbered}

The paper introduces GaelEval, a novel benchmark designed to evaluate
the performance of large language models on Scottish Gaelic across
multiple dimensions. Recognising that existing benchmarks rely heavily
on translation and fail to capture deeper linguistic competence, the
authors construct a three-part evaluation framework consisting of a
morphosyntactic multiple-choice task, a culturally grounded machine
translation task, and a cultural knowledge question-answering task.

The morphosyntactic component is expert-designed and targets
fine-grained grammatical phenomena across a range of categories,
including morphology, syntax, and idiomatic usage. This task is also
administered to human participants to establish a baseline for
comparison. The translation task is built from professionally translated
podcast transcripts, providing a high-quality parallel corpus for
evaluating both English-to-Gaelic and Gaelic-to-English translation. The
cultural Q&A task is generated using an LLM and filtered to ensure
general knowledge relevance, allowing for large-scale evaluation of
culturally grounded understanding.

The authors evaluate 19 LLMs, including both proprietary and open-weight
models, under both English and Gaelic prompting conditions. Results show
that top-performing proprietary models achieve strong performance across
tasks, with one model exceeding the human baseline on the grammatical
task. However, performance varies significantly depending on the task,
with models generally performing better on structured linguistic tasks
than on culturally grounded or idiomatic language. The study also
reveals asymmetries in translation performance and differences in the
effectiveness of prompting strategies.

Overall, the paper demonstrates that while modern LLMs exhibit
impressive capabilities in a low-resource language, their performance
remains uneven and task-dependent. It argues for the necessity of more
comprehensive and language-specific evaluation frameworks to better
understand and improve multilingual AI systems.

### Key findings: {#key-findings-7 .unnumbered}

- **Very importantly** they find that state-of-the-art LLMs perform
  better than human speakers in controlled morphosyntactic tasks. This
  suggests that models are better at learning grammatical structure and
  applying it then previously thought, at least in this controlled
  setting.

- They show that proprietary models consistently perform better than
  open-weight ones, which can raise concerns about the fairness of LLM
  model development, since the larger and better performing models
  remain inaccessible for many.

- They show the importance of evaluating models using a multi-task
  framework. A variance in performance based on tasks is observed.

- Model performance is relatively better on structural grammatical tasks
  compared to idiomatic and culturally grounded tasks, suggesting that
  the models base their language understanding on patterns and
  regularities, lacking a deeper contextual and cultural awareness.

- They find, that prompting language has an impact on performance, but
  this is inconsistent across tasks: small advantage in grammatical
  tasks, and disadvantage in Q&A tasks. Different prompting strategies
  may need to be used depending on tasks for the best performance.

- An inconsistency in the machine translation tasks is also discovered.
  The models perform better on translating from Gaelic to English than
  in reverse. This shows the effect of better and higher amount of
  English training data used for these multilingual LLMs. Thus, text
  generation in a low-resource language still falls significantly behind
  majority languages, which may hinder the usage of synthetic data for
  training purposes.

*Limitations:*

- small sample size for the human baseline

- The MCQA list is quite short

- The cultural benchmark questions and answers are both entirely AI
  generated

- They point out that English-language benchmarks focus on reasoning and
  mathematical ability, which is not assessed here. But it can be
  hypothesized that LLM performance on these tasks would comparatively
  decrease in low-resource settings

### Contributions: {#contributions-6 .unnumbered}

- First multi-dimensional benchmark for Scottish Gaelic

- First human-based baseline used for Scottish Gaelic LLM evaluation

- They introduce a hybrid evaluation method of using both human
  baselines and synthetic results.

- Proved that the grammatical competence of LLMs can exceed humans; in
  these highly controlled settings

- They found that prompt language effects results

### Evaluation/metrics: {#evaluationmetrics-6 .unnumbered}

- MCQA: accuracy (exact matching)

- MT: BLEU, chrF

- They found that charF is better for morphologically complex languages,
  since it is more precise)

- The metrics are not very well aligned with linguistic richness, they
  do not convey the true language knowledge of the model.

### Criticism: {#criticism-7 .unnumbered}

- Most importantly the paper only used 30 participants(reduced from the
  initial 30 after filtering). This is quite a small sample size and
  would not be representative of Gaelic speakers in general. This may
  make generalising the results difficult, although the findings are
  still significant.

- Since multiple choice linguistic questions are used, the true
  understanding of models may be overestimated. Real-world language
  usage would involve generation, variation, context and linguistic
  knowledge (which is represented here with the MCQA task). But, the
  framework only addressed the latter two and find models performing
  worse on the more difficult of the two: context based knowledge
  (cultural context QA task).

- They rely on LLM-generated data for the cultural context Q&A task.
  This can raise many concerns. Self-preference, where the model would
  rate higher or "prefer" data generated by itself, this can result in
  bias towards unknown features and the results can be inflated as well.

- Accuracy and BLEU metrics may be too restrictive for the MCQA and MT
  tasks, they will not capture linguistic variation, which can make the
  results slightly unreliable.

- The finding of "above-human performance" may be misleading, since
  the environment used for the experiments is highly controlled. The
  test setting does not reflect real language usage, which would require
  sociolinguistic variation for example.

### Possible experiments: {#possible-experiments-6 .unnumbered}

- Based on this study, some experiments using generated texts could be
  done. This could increase the available datasets to improve smaller
  models.

- Similarly machine translated text with annotation could be explored.

- A comparison of LLMs versus the specifically Gaelic-trained smaller
  models would be beneficial. Only comparing PoS tagging or other
  singular NLP tasks. Importantly similarly rigorous experimental setup
  is required to make the LLM prompting fair.

### Relevant papers: {#relevant-papers-7 .unnumbered}

There are a lot of relevant papers in this research, thus the below is
not a comprehensive list.

- David Adger (2010) - Gaelic morphology

- Muhammad Raheel Anwar et al. (2026) - MCQs Generation With Large
  Language Models: A Survey of Methodologies, Evolution, and Open
  Research Issues

- Israel Abebe Azime et al. (2025)- ProverbEval: Exploring LLM
  evaluation challenges for low-resource language understanding.

- Ethan Perez et al. (2023) - Discovering language model behaviors with
  model-written evaluations.

- Angelica Romanou et al. (2024) - INCLUDE: Evaluating multilingual
  language understanding with regional knowledge.

- Shivalika Singh et al. (2025) - Global MMLU: Understanding and
  addressing cultural and linguistic biases in multilingual evaluation.

- In Proceedings of the 63rd Annual Meeting of the Association for
  Computational Linguistics

- In Findings of the Association for Computational Linguistics: EMNLP
  2023

- In Proceedings of the 18th Conference of the European Chapter of the
  Association for Computational Linguistics

<hr style="border:2px solid black">

[^1]: [Glasgow University Corpas na Gaidhlig
    dataset](https://dasg.ac.uk/corpus/)
