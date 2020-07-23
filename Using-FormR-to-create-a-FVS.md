Because we are attempting to build a survey using open source software that is replicable and useful to other FVS - I would like us to explore the use of a platform called FormR - its written in PhP and integrates nicely with R. 

You can read the documentation here: https://formr.org/documentation 

We likely need to customize some of FormR's logic to enable the Factorial Vignettes in our study.

Our survey focuses on the privacy preferences of researchers who are sharing, storing, or using sensitive data (e.g. data about human participants)

As a reminder, here is the brief description of what data we are attempting to collect in the survey: https://github.com/BITS-Research/FactorialSurveyDesign/wiki/Design-Specifications 

What FormR allows us to do is show a survey taker a scenario and let them manipulate a scale to enter their agreement / disagreement. We can also use some logic to show the user how their response compares to their peers. Peers might be constructed based on academic title, field of study, or the full sample (we can decide this later). 

Here is the initial things we should explore in FormR: 
- Can we create a branching logic that allows a user to enter a judgement, and then be shown a new scenario (vignette)
- Can we require that users - at minimum - enter 5 judgements of a scenario (vignette)
- Can we shuffle the scenarios so that they are shown a 2nd, 3rd, 4th and 5th scenario based on their demographic OR responses to previous scenarios? 

Some other considerations: 
- We can run FormR on the platform provided by the developers, or we can run our own. For the latter - see instructions here: https://github.com/rubenarslan/formr.org/blob/master/INSTALLATION.md
- If we run the survey on the FormR platform then we need to create a spreadsheet that formats the questions correctly so that we can upload. Please take a look at the example here: https://docs.google.com/spreadsheets/d/1vXJ8sbkh0p4pM5xNqOelRUmslcq2IHnY9o52RmQLKFw/edit#gid=1611481919 and the documentation about the spreadsheet's configuration here: https://formr.org/documentation#sample_survey_sheet 

Nic will provide: 
- The demographic criteria that we will collect for each participant
- The vignette texts 

Here is an example of a previous study with parameters and the interface where users judge the scenario: 

https://github.com/BITS-Research/FactorialSurveyDesign/blob/master/Screen%20Shot%202020-07-23%20at%208.59.10%20AM.png 

https://github.com/BITS-Research/FactorialSurveyDesign/blob/master/Screen%20Shot%202020-07-23%20at%208.59.24%20AM.png 



