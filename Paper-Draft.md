# Introduction
## The ubiquity of Paper in academia, industry across appplicaions
Although the advent of mobile computing is often discussed in tandem with the realization of a paperless office [Sellen], physical documents and paper products remain ubiquitous in our lives [HoloDoc, Li et al.]. Standardized examinations are still administered using paper forms, doctors persist on issuing patients physical notes, and students continue to read from printed articles despite the availability of digital versions. A significant amount of research has been conducted to explain the persistence of paper products in spite of recent technological advancements. Several prior studies focused on distilling out specific physical affordances of paper, such as its organizability in space and its allowance for the interweaving of the reading and writing processes [The Myth of the Paperless Office, Sellen and Richard; HoloDoc, Li et al; Effects of paper on cross-reference readings for multiple documents, Takano et al.; Active reading, Tashman and Edwards; A comparison of reading paper and on-line documents, O'hara and Sellen; Paper as an analytic resource, Sellen and Harper]. Others explored the capacity of paper in supporting collaborative activities [The Myth of the Paperless Office, Sellen and Richard; Paper vs. tablets, Haber et al.].

## Limitations of paper- digitalization
Yet, despite the benefits of paper as a medium, there are evident limitations to what it can afford [The Myth of the Paperless Office, Sellen and Richard]. For instance, digital alternatives to paper allow for faster full-text searching and access to rich media [The Myth of the Paperless Office, Sellen and Richard; HoloDoc, Li et al.]. Likewise, the increasing volume and velocity of big data is gradually rendering the use of paper infeasible for information processing []. 

## Hybrid digital-physical technologies
Several prior studies have recognized that paper and electronic media have complementary profiles of strengths and weaknesses [Bridging the paper and electronic worlds, Johnson et al; Interacting with paper on the DigitalDesk, Wellner]. While earlier works were primarily concerned with enhancing word documents, present research has rapidly expanded to encompass a wider scope of applications, ranging from sticky notes [Affinity Lens, Subramonyam et al.] to comic books [Augmentation not Duplication, Kljun et al.]. Despite the popularization of synergistic digital-and-paper systems, with an increasing number of prototypes being proposed at human-computer interaction conferences like CHI, there currently lacks a systematic method of evaluating the effectiveness of augmenting paper with technology. 

## Addressing the research gap
We propose to rethink the design space of paper products along the lines of the economic concept of utility [Utility of Human-Computer Interactions, Toomim et al.]. We apply [Utility of Human-Computer Interactions, Toomim et al.]'s evaluation framework to the specific domain of paper to quantitatively determine the strengths and weaknesses of different products, and in turn reveal opportunities for further research and design guidelines in digitally-augmented paper technologies. 

## Research objectives 
Concretely, our research objectives were threefold. Our first objective was to identify the uses of paper products in an everyday context, to determine user preferences and needs. Secondly, we wanted to reveal how past research in HCI has addressed these needs via computer augmentation, and to distill a framework consisting of the different dimensions in which the utility of paper products can be increased with technology. Lastly, we wanted to quantitatively evaluate the performance of common paper products using our framework to identify opportunities for future research. We achieved our objectives by carrying out our research in three phases: 
1. We conducted a semi-structured workshop inquiring about participant's daily interactions with paper products. 
2. We performed a systematic literature review of articles in the top HCI conference proceedings and journals which proposed augmented paper prototypes 
3. We use Amazon's Mechanical Turk platform to quantitatively evaluate 12 paper products using our framework.   

## Research questions:

1.With the emerging technologies like Augmented Reality, what design spaces and utilities of paper products could be en-riched, enhanced and explored?Exploration of quantitative measuring methods to specify utility of paper products, e.g., information volume, privacy, ...

2.To what extent some particular attributes of paper product could be measured? 
What quantitatively or qualitatively user-centered measurement framework could help evaluate the utility of paper products?

## Contributions 
This paper offers two core contributions: 
1. We provide a conceptual framework for organizing the aspects that determine the utility of a paper product into 20 dimensions - range of content input, information exploration, information organization, information findability, physical manipulation, collaboration, feedback, personalization, privacy, security, accessibility, cost, information volume, information variety, physical reconfigurability, ease of digitalization, and durability. This framework enables a structured way of talking about augmented paper technologies, and helps with identifying future research directions. 
2. We evaluate 12 common paper products using our framework, revealing the strengths and weaknesses of different products. From a design point of view, the strengths of different products represent attributes to preserve, while the weaknesses represent aspects that can be enriched with technology. 

## Report structure
In the following sections of this paper... 

# Related Works 
* Digitization

* Continued usage of paper
* Augmented reality: Bridging the physical and digital 
* Utility

# Phase 1: Workshop 

## Method

## Findings

# Phase 2: Literature review 
To capture the design space of augmented paper products, we decided to perform a systematic review of novel augmented paper technologies in the HCI field. From a total of 113 publications we were able to identify the common mediums used for augmented paper and extract twenty dimensions defining its utility.

## Method
Following the example of [Caraban, Karapanos, Goncalves, Campos], we focused our search in the top twenty HCI journals and conferences according to the Google Scholar Rankings. We restricted the search range to 2002-2019 to capture all studies on augmented paper following the publication of the Sellen and Harper book []. We included only articles presenting novel prototypes, excluding user study oriented papers and framework proposals. Relevant studies were identified by manually filtering through the online databases of ACM, IEEE, Taylor and Francis, Elsvier, and Springer and filtering through article reference lists.

We firstly searched for articles that featured the the term "augmented paper" and selected out works that meet the criteria articulated above. We then extended our search to works that featured the terms "interactive paper," "paper interfaces," and "paper computing," again selecting out works that meet our constraints. We extended our search because "interactive paper," "paper interfaces," "paper computing," and "augmented paper" all describe the same sort of technologies we are interested in, and are often used interchangeably in the literature [Electronic Popables, Qi and Buechley; PapierCraft, Liao and Guimbretiere; PaperPoint, Signer and Norrie; Interactive Paper, Mackay, Fayard].

The methodology we used to review the collection of eligible documents we assembled is as follows. All documents initially were logged in an excel file. For each article, we first noted the paper product used by the authors as part of their proposed prototype. For instance, reviewing [Affinity Lens, Subramanyam, Drucker, and Adar], we recorded that the paper product that the work intended to augment was sticky-notes. We then identified the different attributes of a particular product that the authors sought to preserve and the attributes that the authors sought to enhance. In [Affinity Lens, Subramanyam, Drucker, and Adar], the authors sought to preserve the tangibility of the sticky-note, while enhancing its findability by incorporating a search by text function. This process of reviewing all the documents was performed by all authors of the paper to control for individual biases. Any inconsistencies were resolved via discussion. Lastly, we organized the attributes we distilled into a coherent framework describing paper utility. 

Overall, we reviewed 113 papers. Table 1 presents a breakdown of the works we reviewed by conference and journal (INSERT TABLE). Figure 1 presents the time distribution of the works. In the following section, we will present our findings about the sort of paper products current researchers are working with and compare our findings to our initial workshop results. We will also present the framework of paper utility we synthesized from our literature review. 

![Publications by Conference](https://raw.githubusercontent.com/ycheng14799/PaperUtility/master/publicatiosnByConference.png?token=AIPBII7QHSAOPT6WV5XDZG25L5XBY)<br>
Figure. The number of augmented paper related publications in different venues as of 2002.

![Publications by Year](https://raw.githubusercontent.com/ycheng14799/PaperUtility/master/publicationsByYear.png?token=AIPBII3V7L4QGG5JTCBEOAC5L5XBQ)<br>
Figure. The number of augmented paper related publications over the years. 

## Common Products
![Workshop versus Literature](https://raw.githubusercontent.com/ycheng14799/PaperUtility/master/WorkshopVLit.png?token=AIPBII6SYMTYEINPETAMUJC5L5KXE)
Fig. An overview of the common products used HCI research for augmented paper prototypes and in an everyday context by participants recruited on a university campus. 

We present our findings on the common products used in HCI research as a base medium for augmented paper prototypes (Fig). We contrast our results from surveying the HCI literature with our workshop findings. 

Combining the results from our initial workshop and our findings from the 113 papers we reviewed, we identified 14 common paper products. The common paper products we identified cover most but not all of the paper products in use. Some of the products in our literature review were customized for a particular study, and therefore did not fall into any of our categories. Conversely, some prototypes make use of multiple paper products. Articles occasionally present their technology as scaleable to all paper products, in which case we only report the paper products that are explicitly demonstrated. 

Overall, our findings reveal somewhat of a discrepancy between the common products used in an everyday context by our workshop participants and in the HCI literature we reviewed. Paper crafts and artworks, semi-structured written forms, maps and spatial plans, and newspapers occupy, in total, approximately 30.1% of the use cases in literature, but 0.0% in our workshop results. We suspect that this might be because maps are currently largely digitized, and because workshop participants are likely to have grouped semi-structured written forms together with printed digital forms. However, if our suspicions are false, it could be a point of concern. A potential implication is that the interests of researchers do not actually match the needs of actual users.

On the other hand, packaging and tissues occupy approximately 25.5% of the use cases in the user workshop, but 0.0% in our literature review findings. This again could indicate a discrepancy between user needs and academic interest. From a design perspective, the lack of current work could indicate an opportunity for future research. 

With that said, there still remains a fair amount of overlap in our results. The overlap indicates that the research level of interest in augmenting the capabilities of certain products corresponds to the usage of these products in an everyday context. For instance, it appears that researchers and users both value printed digital documents as a paper product. The same can be said about books, notebooks, large-scale paper displays, sticky notes, paper cards, and magazines. 

## A Conceptual Framework for Evaluating the Utility of Augmented Paper Products
In this section, we present the design space we defined for the utility of augmented paper products. We organize the attributes we distilled from our literature review using the utility function defined in [Utility of Human-Computer Interactions, Toomim, Kriplean, Portner, and Landay]. We separate our attributes into the categories of task, interface, and context. 

Figure. Design space of augmented paper. We identified 20 attributes that together determine the utility of an augmented paper device.
![Design Space](https://raw.githubusercontent.com/ycheng14799/PaperUtility/master/DesignSpace.png?token=AIPBIIYD3PTBLOVCXIDUDNK5L2AZM)
<br>
### Task
#### Interaction
**Range of Content Input:** This dimension refers to the number of different user input modes a product can have. 
* **Example:** <br>

##### Information Navigation
**Information Exploration:** This dimension refers to the ability to view, examine, and understand an information space.<br> 
* **Example:** <br>

**Information Organization:** This dimension refers to the ability to rearrange the presented information into an ordered format.<br>
* **Example:** <br>

**Information Findability:** This dimension refers to the ability to locate a specific piece of information contained within an information space.<br>
* **Example:** <br>

**Physical Manipulation:** This dimension refers to the ability to interact with a physical product in a meaningful manner.<br>
* **Example:** <br>

**Collaboration:** This dimension refers to the ability to use the same device or product with others to accomplish a task.<br> 
* **Example:** <br>

**Feedback:** This dimension refers to the ability to respond to user actions in a meaningful manner.
* **Example:** <br>

#### User 
**Personalization:** This dimension refers to the ability to change part(s) of a product to match user preferences.<br> 
* **Example:** <br>

**Privacy:** This dimension refers to the degree to which the user of a particular product is able to control their personal information flow.<br>
* **Example:** <br>

**Security:** This dimension refers to the ability to ensure safety from theft, damage, or misuse.<br>
* **Example:** <br>

**Accessibility:** This dimension refers to the ability to accommodate different users with a wide variety of characteristics, backgrounds, physical or mental abilities, or needs.
* **Example:** <br>

### Interface 
#### Intrinsic Properties 
**Cost:** The amount that has to be paid or spent to buy or obtain something.<br>
* **Example:** <br>

**Information Volume:** Information volume refers to the amount of information that a product can contain.<br>
* **Example:** <br>

**Information Variety:** This dimension refers to the number of content forms (i.e. text, video) employed in the presentation of information in a system.<br>
* **Example:** <br>

**Physical Reconfigurability:** This dimension refers to the ability to be shaped into different physical forms.
* **Example:** <br>

#### Digitally Extended Properties
**Ease of Digitalization:** Ease of digitalization is a measure of how efficiently data can be transformed from its original capture format (i.e. handwriting) to a digitally interpretable or processable form. 
* **Example:** <br>

### Context
**Spatiality:** This dimension refers to the quality of being associated with space or an arrangement (location, position, direciton) in space.<br>
* **Example:** <br>

**Temporality:** This dimension refers to the quality of being associated with time or an arrangement in time.<br>
* **Example:** <br>

**Environment:** This dimension refers to the quality of being associated with an environment.
* **Example:** <br>


# Phase 3: Crowd-sourcing 
We wanted to reveal how common paper products perform for each attribute in our framework. We wanted to quantitatively determine which dimensions are lacking and therefore require enhancement for a particular product from a user point of view. We have had some experience with crowd-sourcing, a user engagement method that prior research has demonstrated to be effective [Amazon's Mechanical Turk, Buhrmester, Kwang, Gosling; Crowdsourcing user studies with Mechanical Turk, Kittur, Chi, Suh]. Therefore, we chose to investigate if crowd-sourcing on Amazon's Mechanical Turk for user preferences could reveal the strengths and weaknesses of different products.  

## Method
### Survey Design
To the end of quantitatively measuring user preferences for various paper products in the context of the different attributes defined in our framework, we designed and published a series of surveys on Amazon's Mechanical Turk. All in all, we published twenty different surveys, one for each attribute in our framework that we wanted participants to evaluate our twelve common paper products against. 

Each survey consisted of an instructions page that introduces the participant to the attribute that they are supposed to evaluate various paper products against (INCLUDE SCREENSHOT), a consent form, several demographics questions, and a total of 70 questions asking the participant to perform pairwise comparisons between products (INCLUDE SCREENSHOT). The 70 questions included 4 questions for response quality checking. To control for question order bias, we shuffle the questions for each participant. We also shuffle the order in which the product options are presented to the participant within each pairwise comparison. 

We chose to collect user preferences via pairwise comparisons instead of Likert scales because for several of our attributes, the meaning of different values on the Likert scale is highly ambiguous. For instance, the exact meaning of a difference between a score of 5 or a score of 6 is in many cases opaque. A pairwise comparison, by contrast, is less ambiguous. Likewise, the number of products that our participants have to evaluate against each other is non-trivial. We anticipated that it would be easier for the participant to discriminate between two products than to differentiate among all the products at once and to place them on an interval scale. Several prior studies have demonstrated the failings of Likert scales in providing accurate results and the advantages of using pairwise comparisons for determining user preference instead [INCLUDE CITATION]. 

Fig. Screen captures of the Mechanical Turk Survey
![MTurk Intro](https://raw.githubusercontent.com/ycheng14799/PaperUtility/master/SurveyScreenshots/MTurkScreen.png?token=AIPBII7OEJQUOF5F5UXTLG25L5ZMI)
![Survey Intro](https://raw.githubusercontent.com/ycheng14799/PaperUtility/master/SurveyScreenshots/SurveyIntro.png?token=AIPBII7GA63QROMFPAPKYVS5L5ZMQ)
![Compare Screen](https://raw.githubusercontent.com/ycheng14799/PaperUtility/master/SurveyScreenshots/compareScreen.png?token=AIPBIIYBYLRAF5PWZSDVBQK5L5ZMY)

### Recruiting Participants
Participants found our experiment on Mechanical Turk as a HIT. We restricted participants to Mechanical Turk workers with a greater than 95% approval rating, who were also located in the United States. Workers were provided with a short description of our study objectives and of the task (i.e. number of questions in the survey). Workers were compensated $0.1 for each task they complete. 

### Quality of Responses 
To control the quality of the data we received, we screened the responses for inconsistencies. In our survey, we included several duplicate comparisons. We reasoned that if the participant was genuinely answering the survey questions, their answers to the duplicate questions would be consistent. For example, given two questions asking for a comparison between paper products A and B for a particular attribute, we expected the participant to answer either A twice or B twice. With this consistency check, we omitted 35.7% of the responses we received. Ultimately, we used 200 survey responses for our analysis, ten for each attribute to control for inter-worker biases.  

We measured the level of agreement among the remaining survey responses with an overall Fleiss Kappa statistic [Measuring Nominal Scale Agreement Among Many Raters, Fleiss]. The Fleiss Kappa of our data was calculated at 0.611, indicating a substantial strength of agreement [The Measurement of Observer Agreement for Categorical Data, Landis and Koch].

### Calculating a Preference Score
We wanted to assign a single numerical value to a particular product's relative performance for a given dimension of paper utility. Therefore, with our pairwise results, for each attribute, we calculated the Bradley-Terry scale value for each product [MM Algorithms for Generalized Bradley-Terry Models, Hunter]. The Bradley-Terry scale value for each product is an estimate of the probability that users will pick that product when considering a certain attribute. We equate that probability to user preference, and in turn user understanding of the performance of a particular product in terms of a given attribute.  

To evaluate whether our Bradley-Terry scale values describe the pair-wise comparisons well, we performed a statistical hypothesis test. We assumed the following as our null hypothesis: the difference between the predicted probabilities of our model and the actual probabilities equals to 0. We designated a significance level of 0.05. After calculating p-values using a z-statistic, we found that all of our p-values were greater than 0.05, hence our null hypothesis holds true. We took the statistical validation of our null hypothesis to mean that the Bradley-Terry model we optimized for fits our data well.

## Findings: Strengths and Weaknesses of Common Paper Products
We examined the Bradley-Terry values we obtained through the lens of novel interface and interaction design. We firstly wanted to identify the aspects of different paper products that should be preserved when building new augmented paper prototypes. Secondly, we wanted to identify the weaker aspects of different paper products. The weaknesses of different paper products represent concrete opportunities for further research and innovation. Fig. shows the product rankings and Bradley-Terry scale values for each attribute. 

Fig. Bradley-Terry scale values of the products for each attribute. 
![BT scale vals](https://raw.githubusercontent.com/ycheng14799/PaperUtility/master/SeabornGraphs/BTLScaleScoreParallel.png?token=AIPBII6R4UZE6WSNWVRHYCC5L53CQ)<br>
A cropped version of the graph above excluding the skewed data-point for durability:
![BT scale vals cropped](https://raw.githubusercontent.com/ycheng14799/PaperUtility/master/SeabornGraphs/BTLScaleScoreParallelCrop.png?token=AIPBII2FYPJX3VBVLMWXC5S5L53DC)



Fig. Attribute performance of each paper product
![Radar](https://raw.githubusercontent.com/ycheng14799/PaperUtility/master/SeabornGraphs/radarCrop.png?token=AIPBII77UF7MSTG7VNT6PQS5L57JE)<br>

Fig. Comparing the attribute performance metrics calculated from crowd-source results and the distribution of work over attributes per product from literature review

# How to use the conceptual framework

# Discussion & Future Work 
