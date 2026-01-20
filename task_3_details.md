# Task 3:
Extract ONLY pre-treatment candidate confounder proxies (U) that may influence both
(a) maintenance of social relationships and
(b) cardiovascular health.

## Do NOT extract:
- social interaction itself
- effects caused by social interaction
- outcomes or symptoms

## Rules:
- Use "unknown" if not mentioned.
- Evidence must be an exact quote or empty string.
- Timing = "pre" unless the text explicitly implies it occurs after social maintenance.
- Output VALID JSON ONLY.


## Candidate proxy confounders (U)

Structured variables intended to proxy latent factors that may affect both A and cvhealth:
- financial_strain
- employment_stability
- baseline_health
- exercise
- diet
- sleep_quality
- substance_use
- stress_level
- coping_planning
- caregiving_burden
- access_to_care

Each each confounder was LLM-extracted and encoded as an ordinal categorical variable with the following levels: absent | low | medium | high | unknown


## Treatment

* **Social maintenance (A)**: binary indicator derived from text, where

  * (A = 1): explicit maintenance of social relationships (family, friends, coworkers)
  * (A = 0): absence of such interaction

## Observed covariates (X)

Numeric or categorical variables collected independently of text:

* age
* race
* sex (female)
* household size
* marital status
* education
* neuroticism
* early life adversities
* number of chronic diseases

These represent standard demographic and psychosocial controls.

## Results

### Baseline model: ($Y \sim A + X$)

* $(R^2 \approx 0.15)$
* Indicates modest but meaningful predictability of cvhealth from observed covariates and social maintenance.

### Residual model: ($r \sim U$)

* $(R^2 < 0)$
* LLM-extracted proxy confounders explain **none** of the remaining variance after accounting for (A,X).

### Residual model: $($r \sim X + U)$

* Performance degrades further.
* Suggests (U) does not complement (X) even in residual space.

### Refit model: $(Y \sim A + X + U)$

* Slightly worse MAE, RMSE, and $(R^2)$ than baseline.
* Adding (U) introduces noise rather than signal.


### Analysis:

**financial_strain**
| value   |   count |
|:-----|--------:|
| unknown                  |    1470 |
| high                     |      27 |
| low                      |      24 |
| absent                   |       9 |

**employment_stability**

value   |   count |
|:---------|--------:|
| unknown                      |    1472 |
| high                         |      20 |
| low                          |       9 |
| absent                       |       2 |

**baseline_health**

value   |   count |
|:----|--------:|
| unknown                 |    1466 |
| high                    |      28 |
| low                     |       4 |
| medium                  |       2 |
| absent                  |       1 |

**exercise**

value   |   count |
|:-----------------|--------:|
| unknown          |    1598 |
| high             |     270 |
| low              |      20 |
| medium           |      16 |
| absent           |       2 |
| present          |       1 |

**diet**

value                     |   count |
|:-----------|--------:|
| unknown                        |    1616 |
| high                           |     120 |
| low                            |      15 |
| medium                         |       5 |
| absent                         |       5 |
| absent|low|medium|high|unknown |       2 |
| moderate                       |       1 |

**sleep_quality**

value   |   count |
|:--|--------:|
| unknown               |    1565 |
| high                  |      25 |
| low                   |       3 |

**substance_use**

value   |   count |
|:--|--------:|
| unknown               |    1448 |
| absent                |      72 |
| high                  |       8 |
| low                   |       6 |

**stress_level**

value   |   count |
|:-|--------:|
| unknown              |    1468 |
| low                  |      88 |
| high                 |      86 |
| medium               |       6 |
| absent               |       4 |
| not mentioned        |       1 |
| try not to stress    |       1 |
| low|unknown          |       1 |

**coping_planning**

value          |   count |
|:-----------|--------:|
| unknown                        |    1423 |
| high                           |     346 |
| low                            |      24 |
| medium                         |      12 |
| absent                         |       9 |
| present                        |       1 |
| work on letting go             |       1 |
| absent|low|medium|high|unknown |       1 |

**caregiving_burden**

value         |   count |
|:------------|--------:|
| unknown                         |    1437 |
| high                            |      46 |
| absent                          |      20 |
| low                             |      16 |
| medium                          |       3 |
| spend time with positive people |       1 |

**access_to_care**

value   |   count |
|:---|--------:|
| unknown                |    1504 |
| high                   |       8 |
| known                  |       1 |




|         Column             |#null|
|:---------------------------|----:|
| financial_strain_value     | 588 |
| employment_stability_value | 615 |
| baseline_health_value      | 617 |
| exercise_value             | 211 |
| diet_value                 | 354 |
| sleep_quality_value        | 525 |
| substance_use_value        | 584 |
| stress_level_value         | 463 |
| coping_planning_value      | 301 |
| caregiving_burden_value    | 595 |
| access_to_care_value       | 605 |

financial_strain 

|      | Wpractice                                                                                                                                                                                     |   financial_strain_value |
|-----:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------:|
| 1143 | Try to live my life so that I won't have to be sorry or apologize. Try to plan ahead and avoid problems ahead of time. Enjoy the time I have (however long that is) and the people I am with. |                      nan |
employment_stability 

|      | Wpractice                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |   employment_stability_value |
|-----:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------:|
| 2081 | I spend my time and resources on things and activities that give me pleasure or satisfaction. That is the brief summary but to be specific, I travel to interesting places, go on an adventure. Sometimes with a friend or sometimes solo. I spend lots of time with my dogs. i am financially secure and make sound decisions to make sure it stays that way. I'm making an effort to live a healthier lifestyle. I go to bed when I'm tired and get up when it suits me. Every day is a vacation but without the suitcase, thanks for the opportunity to participate in the study. Bye... |                          nan |
baseline_health 

|    | Wpractice                                                                                                                                |   baseline_health_value |
|---:|:-----------------------------------------------------------------------------------------------------------------------------------------|------------------------:|
| 89 | I love my work. Help my co-workers. I spend a lot of time with family & grandchildren. Keep busy gardening, shopping, etc. Attend church |                     nan |
exercise 

|     | Wpractice                                                                                                                                                            |   exercise_value |
|----:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------:|
| 326 | Pray and thank the Lord every day. Exceed expectations that others demand of me. Stick to a routine that works for me. Think about what I eat and how healthy is it. |              nan |
diet 

|      | Wpractice                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |   diet_value |
|-----:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------:|
| 1620 | I try and find something productive to do each day and focus on that. I go to the gym 4-5 times a week in the morning. I set up outings with my grandchildren. My wife and I will set up museum trips and go out to lunch. I am very involved in photography and go out on photoshoots. Sometimes I will just read. Again most important to me is to have some sort of a productive event set up to look focus on. Also I am very lucky that my wife and I enjoy each others company and we can spend quiet time together which helps me feel content and happy. In closing I enjoyed this experience and hope my participation was valuable to you. |          nan |
sleep_quality 

|      | Wpractice                                                                                                                                                                                                                                                                           |   sleep_quality_value |
|-----:|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------:|
| 1507 | I make a conscious effort to stay calm with my wife and kids. I seem o lose my temper the quickest with those that i am closest, so I need to keep my emotions in check. I also enjoy driving, running, or doing any activity solo to give me time to relax, decompress, and think. |                   nan |
substance_use 

|      | Wpractice                                                                                                                                                                                                                                                                                                                                                                                                                                          |   substance_use_value |
|-----:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------:|
| 1461 | After dealing with bouts of depression over the years, my wife is my rock. By talking with, and discussing about where I'm at, it's become easier to move out of a depressive crack. I've also have gotten better at talking myself out of bad attitudes when things go wrong, just by verbally telling myself I can change this situation. With age, it's easier to realize that to "stress over things one can't change, is not worth the time." |                   nan |
stress_level 

|      | Wpractice                                                                                                                                                                                                                                                                                                                                                     |   stress_level_value |
|-----:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------:|
| 1950 | It is important for me to have time to do things that 1) intellectually challenge me 2) keep my hands busy like cooking woodwork, gardening. 3) keep time to be quiet preferably walking by myself (and my goofy dog) outside. I need time outside 4) engage my imagination (reading, movies, thinking and my own stories, artistic parts of gardening, etc.) |                  nan |
coping_planning 

|      | Wpractice                                                   |   coping_planning_value |
|-----:|:------------------------------------------------------------|------------------------:|
| 1158 | I work hard and try to keep bills paid & food on the table. |                     nan |
caregiving_burden 

|      | Wpractice                                                                                                                                                                                                                                                      |   caregiving_burden_value |
|-----:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------:|
| 1463 | I spend as much time as possible with animals. I try to plan ahead so that I can accomplish what I want to. I am always available for my family and close friends. I take care of my physical self. I always make sure to have a bit of "alone" time every day |                       nan |
access_to_care 

|      | Wpractice                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |   access_to_care_value |
|-----:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------:|
| 1984 | My life is going really well, and I maintain that satisfaction and happiness in three ways: I nurture the relationships in my life that sustain and enrich me, I make sure to spend time doing things I enjoy that are purely for me, and I take pride in my work, constantly challenging myself to do better. The most important thing in my life my relationship with close family and friends. There is no one I'd rather spend time with than my husband and son and so I ensure that the 3 of us spend time together and that I spend time with each of them alone. I have always made sure that my husband and I had "date nights" throughout my son's entire childhood. My friends are also critically important to me, so even when I'm overwhelmed with obligations, I always have time for them--I make sure of it, even if it means sacrificing work time or personal time. I am rewarded ten-fold in the love my friends have for me. Second, even as a new mother ten years ago, I have always insisted on making/finding time for participating in the activities that bring me joy, that are just for me. These include playing music in an orchestra, hiking, mountain, biking, other physical activities, and reading. With careful time management, I've found I can have time for fun (many mothers forget how important this is!). Finally, my work (writing and editing-- probably not obvious from this terrible essay!) is very important to me, and I work hard at it, making sure I've always done the best work I can. I also embrace new challenges and push myself to take on new projects. I thrive on positive feedback and love knowing that something I've produced is truly good--these outcomes also make my life go well for me. I am not a religious or spiritual person, so I hesitate to say that I am "blessed" as that word does not hold much meaning for me. But I do think that I am very lucky, and have sustained that luck through focusing on my family, my work, and my hobbies and activities. Mid-life has been very rewarding for me so far! I hope to tell you the same thing years from now! |                    nan |
