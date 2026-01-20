# Task 1
Extract whether the text explicitly indicates social interaction with family or friends.

## Definition:
A = 1 → Explicit mention of spending time with family or friends.

A = 0 → Explicit lack of such interaction or no mention.

## Rules:
- Explicit mention of communicating with family/friends (call, talk, visit, spend time)
- OR participation in community/group activities
- OR regular social routines (date night, church, clubs)
- Do NOT infer beyond what is written.
- If unclear, choose 0.

## Does NOT count:
- General statements like "love my family"
- Aspirations without behavior description
- Living with others without interaction mentioned

## Model used: Qwen 2.5 7B Instruct

## Analysis

### Counts
|   A |   count |
|----:|--------:|
|   0 |    1465 |
|   1 |     651 |

#### Examples
|      | Wpractice                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |   A |
|-----:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----:|
|  603 | I take life one day at a time. I pray and try to apply the Holy Scriptures to my daily walk and have faith that God will take care of me here and in the hereafter. I don't sweat the small stuff, choose my battles wisely. I take time to smell the roses and laugh a lot. |   0 |
| 1341 | I try to start every day thanking God for the day and pray that God\'s blessing and favor will be in my family and friends, military, country and my church. I am a member of Bible study groups and the WINGS (women in God\'s service) group at our church. I have many "sewing" friends. We make baby dedication quilts for church and wheelchair blankets and bags for the Houston VA Hospital. I collect hotel soap, shampoo...from friends and neighbors for the homeless vets-a friend takes them to the VA where they are distributed. My husband and I go to many, many grandchildren activities and enjoy every minute of watching them. We also go to Big Green Egg coaching events. We have many friends that do this! We have traveled around Texas, Arizona, Oklahoma, Colorado and Georgia doing this. It is a great group to be with. Thank  you! |   1 |
| 1405 | I pray a lot. I try to smile and stay positive as much as possible. When problems arise, I talk about them with friends and family.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |   1 |'



# Task 2
Rate linguistic complexity as a proxy for cognitive ability based ONLY on the text.

Do NOT infer intelligence, education, or health.

## Scales:

5-level Likert (L5):

1 = very simple vocabulary, fragmented, minimal abstraction

2 = basic vocabulary, concrete statements

3 = coherent sentences, moderate structure

4 = abstract reasoning, planning, nuanced themes

5 = sophisticated vocabulary, layered reflection


## Analysis

### Count
|   cognitive_L5 |   count |
|---------------:|--------:|
|              1 |      56 |
|              2 |    1225 |
|              3 |     808 |
|              4 |      29 |


|   cognitive_L2 |   count |
|---------------:|--------:|
| High (3, 4, 5) |     837 |
|     Low (1, 2) |    1281 |


### Examples

|      | Wpractice                                                                                                                             |   cognitive_L5 |
|-----:|:--------------------------------------------------------------------------------------------------------------------------------------|---------------:|
| 1781 | I try not to take life too seriously and instead view it as a fluid, flexible and varying phenomenon that has no essentialness to it. |              4 |
| 1866 | Pray pray pray and crafting. |              1 |
| 149 | I study and read the Bible and go to church. Listen to John Haga tape and Perry Stone. |              2 |