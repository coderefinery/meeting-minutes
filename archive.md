## 2026-12-14

Attending: MJ, FR, SW, HM, SR, MM, AHM, JM, BL, DI

- Short report from learner persona workshop, please add your thoughts

- Report from the MOOC working group
    - started over a year ago
    - https://hackmd.io/@coderefinery/coderefinery-git-intro-mooc
    - lots of people showed interest, not many active
    - started with a RISE MOOC platform (Canvas), some trainers got access
        - trial course set up
        - some additions in our normal workshop materials
        - later realized: should be platform agnostic, some other platforms/ways investigated,eg EOSC
        - idea: evaluate exercises, quizes and how to give credit
- Zulip integration as discussion forum?
- Infrastructure updates discussed last week, video cutting
- Gaps in provision of CodeRefinery materials and gathering feedback
    - MOOC could fill this
    - Since we are all busy, think incremental changes, and using things we already have
- Asynch learning material
    - need maintenance, keeping relevant
    - how to hook people, initiate some purchase later?
        - What could we offer after we got people hooked by basic free training
- Maintainance: integrated into sphinx lesson, generating two different formats from our basic lesson markdown
- We could create "MOOC" lesson based on some older materials that we do not teach anymore?
- Could provide opportunities for other timezones
- Current primary focus: Get our work funded, sustainable. Maybe the hook for purchased
- Name important: On-demand
- MM: Feedback mechanism important
    - in-person: relationship between teacher and learner
    - Online: How could we get feedback about their learning?
    - One way: collaborative notes, but only during workshop
- Feedback from people joining at different times? How can we be reached? What students are struggling with.

## 2026-12-07 

New zoom link: https://cscfi.zoom.us/j/69840878342?pwd=pIJGjxCKe1MPTgJrtWIaWa7NkabPoe.1

Attending: SW, SR,TP, FR, BT, JH, BL
  
- FYI: 
    - Current scenario in proposal: CR4 (the project) ends in the end of 2027, CR Governance charter takes over after that
        - NO: Multiple different scenarios around
        - SW to find document with dates
    - 2027 workforce to be decided mid December, talk to your steering group representative about your availability and funding
    - NoBSC registration and submission open: https://aaltoscicomp.github.io/NoBSC27/

- Infrastructure update suggestion by Frankie
    - Development hell comparison british train network and CodeRefinery MOOC
    - Fancy things that have been done before in other places: high speed rails and MOOC
        - Could be separate systems
    - traditional MOOC
        - peer grading, async vs sync
        - progress tracking needs sys admin and cyber security concern
    - Proposal for working group:
        - rationalise infrastructure (less copying, repo)
        - style guide/design system for website (help LLM assisted stuff looking good)
        - enabling workshop and async (MOOC like)
    - Workshop mode: currently too many differnt links -> providing a frame for eevrything
    - CR Async: Improve experience of watching old videos, tracking progress, certificate tasks 
    - No service side component
    - Comments: 
        - From a MOOC sceptic: Nice things of CR, setting CR apart: interactivity withing the lesson. There should be some way to ask questions and get answers in reasonable time. Wondering how much effort is worth it for async things.
            - An alternative way to get the knowledge without a workshop
            - Consider: what do we want to spend our time on?
        - Zulip could be used for questions and interaction
            - from zoom chat: IT could even be some form of bot, that throws questions into Zulip and possibly returns answers into some HackMD?
        - Sustainability: **What is in it for CR to be doing this?**
            - Maintenance?
            - People could have a look and then request new courses
- Pubudu: Has developed RAG system to work with training materials
    - Who funds the AI tokens?
    - University runs locally the test instance in Norway

- Next week: MOOC update



## 2026-11-23

Attending: SW, MJ, BL, HM, BT, RD, SR, DI, MM

- FYI: 
    - Governance group had first meeting last week: Build common understanding of what CR is, who it is for, and what it offers to different stakeholder groups; next meeting 18.12
    - Steering group meeting on 15.12: Confirmation of available working hours for 2027 per partner
        - Work planning meeting for 2027 with team: Wed 16.12 / Thu 17.12 at 13 CET or 21.12 at 14 CET (team meeting time) -> SW to send scheduling poll with few dates -> https://www.when2meet.com/?40029853-dnUMc
            - Workshops
            - Outreach / Sharing 
            - Sustainability topics: Maintainers, governance, ways of working
            - MOOC / self-learning CodeRefinery (in itself not a sustainability plan)
- December team meetings
    - 30.11 open chat, no hosts no decisions
    - 7.12 Info and discussion on suggested infra updates (no decision yet, just building common understanding)
    - Additional suggestion: 11.12 9/10/11 CET to work on learner personas for workshop/lessons
        - 11.12 10 CET, SW will send invite; done
    - 14.12 Info and discussion on MOOC progress (no decision yet, just getting to same page)
    - 16/17/21.12 (see above)

---

To be continued in January (not discussed in this meeting):
- Continuation of workshop discussion from last week: Exercises during the workshop
    - Week 1 is good, interactive & engaging
    - Week 2 lessons: What can we add/mark optional for learner engagement?
        - Reproducible research
        - Social coding
        - Documentation
        - GenAI
        - Testing
        - Modular code development

## 2026-11-16

Attending: MJ, FR, SR, MM, RD, HM, DI, SW

- Spring workshop: March 9-11 and 16 - 18 2027.
    - Sign up your interest in roles: https://coderefinery.zulipchat.com/#narrow/channel/316508-coderefinery-tools-workshop/topic/Spring.202027.20CR.20workshop/near/639663807
    - Time:
        - 10-15 CET (2 hours + 1 hour break + 2 hours)
        - Demo/Discussion vs **hands-on exercises**? 
            - "What would you think is most beneficial for the time we have?"
                - Breakoutrooms until xx:20
                - Notes: 
                    - Room 1:
                        - Demo, type-along, exercise
                        - Type-along most difficult, difficult to catch up after getting lost/having issues
                        - **Different lessons can use different strategies**
                        - Lessons can provide basic foundation of concepts, even if not actively used.  This is still good.
                        - Most important is maintainers/instructors take clear stance on how they prepare and tell their audience
                    - Room 2: 
                        - Some excersises are good to force people to **focus**. May be not enough time for some lessons. The  Git intro excecises are not complicated .
                        -  Important have them during lesson, not as homework 
                        -  **Need to plan time better** and make the excersise simpler that could be completed within the provided time.  
                            -  Exercises need to be engaging
                        - As participants should take some responsibility that they do learn something from the course. Excersises would help active learning (passive listnening)
                    - Room 3: 
                        - Michele says that learner personas would help to estimate the amount of time it actually takes to do the exercises and how interested they are in a hands on approach (he is obsessed with learner personas)
                        - Frankie says that the git exercises should not be compromised on versus what they are now :+1:
                        - Week 1 seems ok. Week 2 lends itself maybe to be less hands-on (but for higher engagement we need a mix)
                        - different levels of committment 
            - Common discussion: 
                - Making exercises accessible, meetinng learners where they are
                - Week 1 is pretty good these days, including exercises
                - Considerations per exercises
            - -> Expectation management/installation
    - Tabled for later (not disucussed in this meeting): 
        - Lesson order
            - Move GenAI earlier?
        - Difference between week 1 +2 : 
            - Advertize git and week2 separately?
            - Have intro ("how it all connects") to week 2 in week 1?

- CodeRefinery MOOC
    - One Suggestion: "better on demand self-learning"
        - issue on between space navigation has been open for a while and could be worked on: https://github.com/coderefinery/coderefinery.org/issues/697 instead of MOOC
        - make it a bigger working group
        - What is MOOC?
            - synchronous (longer timeouts), active teachers, involve massive group of learners?
            - Naming needs to be discussed.
            - Could mean adding self-assessment
    -> Tabled to become its own meeting, 1 hour in future; following was not discussed:
    - Working group needs new lead to coordinate and move things forward
    - Trial with subset of lessons?
    - What can be done without full LMS? "Advancing self-learnability without disturbing normal workshop"

## 2026-11-09

Attending: RD, HM, FR, BL, MJ, JM, SM, SW, MM

- Clarification: CodeRefinery will run as before also in 2027, no changes for you, including in-person meetup; changes will apply to after 2027!
- Governance group will meet soon to prepare the "beyond 2027" structure
- Working groups status
    - MOOC: Meeting postponed
    - Paper: Questions asked during meetup -> will go into paper
    - Citable lessons: TODO: PR needs review: https://github.com/coderefinery/coderefinery.org/pull/970/changes
        - FR will take a look
    - New: Seminar series needs pool of hosts, volunteers? Starting spring 2027
        - Length: ~ 1 hour, small intros and let people follow up after
        - Host: BL, SM
        - Topics: 
            - Agentic AI: BL
- CodeRefinery spring workshop: March 9-11 and 16-18 2027
- CodeRefinery at Nordic Love Data Week
    - Mon 8.2 morning (or other day that week) 
    - "What is CodeRefinery and why should you join (target group: students, researchers, all coders). Potential title to reflect the theme: Take good care of your code with CR"
        - How long? -> SW
        - HM interested
- CodeRefinery in-person instructor training after Nordic-RSE conference 2027, 17.-18.6.27
    - Trainers: RD, BL, ...? 
    - Audience: New and old instructors
- CodeRefinery at XXX (your local or field conference here)?
    - IGARSS in Iceland
- Flyer? 
    - https://github.com/coderefinery/posters
    - Nothing general exists, can be created

## 2026-11-02 Lesson and instructor training updates

Attending: RD, MM, VCR, DI, JM, MJ, BL, OT, BT

- Any follow-up thoughts on the meetup last week?
    - Good to meet, we should do it more
- Workshop in March: no comments, on track
- Python for SciComp: on track as far as we know, no comments
- RD:CodeRefinery manuals stuff to add (instructor training, lesson development, etc)
    - Big vision: Based on the meetup, I wanted to add some stuff to our material.
    - Example things to add to https://coderefinery.github.io/sphinx-lesson-template/ - so lesson maintainers can use best practices
        - Tabs
        - Dropdown box for advanced informaiton
        - Optional lessons
        - Recommendation to have more images (not AI, proper license, source so they can be modified easily)
            - How to people make figures? draw.io, typst, Mermaid
            - Also it's nice to draw/sketch figures during the lesson itself.
            - Even if figures are made live in front of learners, having base figures for instructors to copy from.
            - Can we get some internal training on making nice figures quickly?
        - Labeling advanced and optional material
    - Lesson design (under "lesson development" on https://coderefinery.github.io/manuals/)
        - Learner personas, at what level should you be teaching? How to make it appropriate for a wide audience?  Document what we expect for our typical lessons.
        - Our goal of teaching is broad intro, but you can't teach too much technically
    - Instructor training: additions/improvements
        - Do we need a fourth instructor training session, or repurpose some of the other ones?
        - How to present with free-flowing material.
          - Slow down everything
          - go through front page
          - show sidebar
          - hover mouse curser over what you are presenting
        - Roleplay for some of the things
          - Presenting
          - Adapting to audience
        - Why not make it part of existing sessions?  No need to make it longer.

## 2026-10-12 Working groups status and invites

Attending: RD, JR, MJ, FR, BL, DI, SR, HM, MM

- Working groups - status, help needed and retirement
    - CodeRefinery MOOC
        - active; new person joining in January to contribute, plus new CSCer
        - Next meeting: October 16 at 15 CET
    - Data steward learner persona: restart in mid Nov
    - Citable lesson 
        - Mostly done, feedback wanted, blogpost to be done
    - Social Coding
        - Lesson updates happened
        - Not enough feedback from workshop
        - Additional podcast planned by Sabry
            - Discussion with lawyer
    - EVITA (https://www.evitahpc.eu)
        - out of scope for CodeRefinery, but share with your HPC friends
        - lets retire this
    - CodeRefinery paper
        - eg 10 simple rules style for doing CR workshop
            - legal stuff could be added by Sabry
            - strength of CR: very clear what can and not be done with our materials
        - RD: some old possibly useful link: https://coderefinery.org/blog/2022/10/17/future-of-teaching/.  If it's about main parts of the CR style, my list includes: co-teaching, notes doc, livestream, portrait screenshare, local classrooms, lesson format.
    - Coding with AI
        - stays active
    - Team recognition: WIP
- New working groups suggestions
    - Lesson maintainers
        - Meets every second Friday each month, contact SW if you want to become a CodeRefinery lesson maintainer
    - Learner personas for the workshop/lessons: [Preliminary notes](https://hackmd.io/@coderefinery/learner-persona)
        - For guiding changes to lessons based on common vision
        - General learner personas could also be added to workshop page, manuals
        - List them in each lesson
            - Section should be added to lesson template also
        - MM happy to lead
    - Good to have: 
        - Zulip to blog? Making knowledge available outside of chat -> Take up with whole community. 
- AOB
  - RD: Anyone have a blog that can be added to the nordic-rse blog aggregator?
      - CR blog included :) 
          - Note: if you want to blog for CodeRefinery, please do make suggestions, anything related to our work here is suitable


## 2026-10-05

Attending: AV, MJ, JM, SM, FB, MM, BT, RD, HM, TP, FR, SW

Topic: Workshop lessons learned and feedback

FYI: 
- Carpentries partnership, e-mail coming, contact SW if interested in self-development as teacher
- NeIC/ CodeRefinery certificate of participation, e-mail coming
- CodeRefinery townhall meetings, two alternatives, same content: October 6, 10 CET, October 8, 14 CET
    - Info about NeIC ending, Q&A, discussion, open for all
- Making CR lessons FAIR blogpost WIP: https://github.com/coderefinery/coderefinery.org/pull/970 - comments welcome
- CodeRefinery spring 2027 suggested dates: March 16-18 and 23-25 

Call to action: 
- Anyone interested in doing some data science with data from the recent workshop? 
    - Live views + twitch recording views, questions asked, PRs/issues, lesson page access, YouTube views. 
    - Data can influence decision making about the workshop
    - MM interested
    - Classroom data: SW to send email to hosts (for Oslo also send to FB in addition to Virginia)


#### One good thing - one thing to improve

1. Think about below topics on your own, until xx:23
2. Discuss in breakoutroom (choose most interesting categories for you), take notes below, until xx:30 and next one until xx:45, come back to main room when out of discussion topics :)
3. Share highlights in main room 

**Categories:** 
- Instructor/helper preparation
    - Good: 
        - Instructor prep sessions: good opportunity to test setup, screenshare works, practising coteaching mechanics... (even if it is repetitive: we will do it again next time in any case)
    - To improve: 
        - Earlier testing of technical setup especially regarding screen sharing (especially for new instructors)
- Communication with team
    - Good: 
        - I think everything was good
    - To improve: 
        - More "invasive" hints to questions (maybe Host speaking from the off, instructor panel)
        - Updating materials right until the last minute can be a bit stressful/prevent collaboration
            - Not all changes done last minute do need to go in before teaching
            - Tip: Have personal fork with notes
            - Feature freeze for larger merges (more than typo, format) :+1: 
- Teaching presentation
    - To improve: 
        - Self criticism: Need more rehearsing and better lesson plan preparation
        - Some points in the notes needed more attention from the teachers (esp. Modular Code development)
        - Not introducing topics pre-introduction (e.g. conda not needed for the git lessons)
- Lesson materials
    - Good: 
        - Lots of work on the testing lesson (thanks Anja and Johann, and Radovan)
        - Together with Julia managed to get Gitlab pretty much everywhere
    - To improve: 
        - Reproducible research will need to be updated with uv/pixi/etc coming up. We were thinking about already doing it this year, but it felt like a "not yet"
        - Modular code lesson needs improvement, though the details are difficult to decide (to be discussed?)
        - Testing lesson still needs (imho) some fixes and streamlining. We have opened issues, PRs are underway
- Workshop setup (6 "half days", content distribution, number of exercises, .. )
    - Good: 
        - We managed to have a KIT in-person classroom! physical advertisement somehow worked!
        - content overall is good
    - To improve: 
        - clearer prerequisites for second week, because the amount of different things is huge
          - learner personas? 
          - per lesson and for week 2 as a whole
        - second week spread out more would help with 'digesting' topics
        - Git a bit "too long" while too little time for week 2 topics. 
            - A lecture about typing/linting + GitHub actions/ci/cd for that in week 1? ( actions are in docs and testing lessons, but introducing these things earlier would help)
        - 30 minute padding is a bit confusing. Sometimes the day ends early and other times it goes all the way to the hour. It's useful to have some padding but it sometimes ends up taking away from the afternoon. Maybe less padding and just try to run to schedule really hard?
- Full workshop experience in your role
    - Good: 
        - I enjoyed teaching +
        - Meta-comment: I am fine with not everything being perfect because I know we can improve/align better next time, because epistemology is solid
    - To improve: 
        - I think I need to decide more clearly if I should focus on teaching or supporting 


##### Highlights from participant feedback

Many happy learners :heart: 

- Audio test balancing important to do before each lesson
- Help instructors get microphones
- Twitch blocked on some org computers -> YouTube for streaming?
- Answering questions by demonstration
- Show how to clean up after git lessons
- Lots of love for interactive exercises
- Live help sessions wished
- More time for reproducible research 
- Wish for separating Q&A and teaching session

## 2026-09-28

Attending: MJ, JM, SW, SM, BT, HM, SR, RD, OT

- Workshop updates and questions
    - Social coding lesson tomorrow with new materials
    - There may be questions we do not know, please no use of LLM to answer questions (they are biased towards US regulations), rather say we do not know and will find out later. 
    - install help session tomorrow morning at 10 CET, please join if you can help
    - studio links are in calendar invite
    - PR waiting for GenAI
- CodeRefinery townhall meetings: General meeting for the extended CodeRefinery community. We will have same discussion at the in-person meetup, so do not worry if you cannot join the townhall. 

- RD: "lesson contibution guidelines" from last week, I mentioned it but needs higher authority to decide (I don't have anything new to say, )
    - > We will do dedicated session on contribution guidelines after workshop

## 2026-09-21

* We talked abou the workshop this week
    * All seems to be going well
    * We had a prep session this week
    * Idea: it seems March has a lot more breakout room interaction than September - like peolpe have more time in March
        * Could it be March is the normal teaching (like we do now) and September is more MOOC-like (materials online, flipped classroom, our sessions are focused on exercise help).
* Copenhagen in-person meeting
    * No questions, is OK
    * Ideas to discuss
        * March normal teaching, September MOOC
* RD: lesson contribution guidelines
  * some time ago I said I would update lesson contribution guidelines to say that big changes are infrequent and you should mainly send suggestions about big changes
  * Right now it says go ahead and submit big stuff (which isn't realistic)
  * PR implementing this: https://github.com/coderefinery/manuals/pull/293



## 2026-09-14

Attending: BT, MJ, RD, BL, JM, SW, JR

- Installation instructions
    - Instructors check and if needed update for your exercises
    - Tester needed for each OS
        - Linux: JM
        - Windows: JM
        - Mac: BL
- Workshop status
    - ~~URGENT: New instructor needed for git day 1 morning!~~ Teaching both is ok for Jarno
    - Classrooms
        - Kiev: SW onboarding with classroom tomorrow.
        - All other classrooms now on workshop page
    - Registration, about 200 at this moment
    - Exercise list: https://coderefinery.github.io/2026-09-22-workshop/exercises/ , check and update if needed
    - Helpers needed: Add yourself to the sheet for: 
        - Notes
        - Exercise zoom 
    - Monday morning final instructor check to test screenshare and audio, Monday 21.09 at 9 CEST; you can also join Monday 28.09 if you are teaching second week
        - Join 30 min early before your session, if you would like to test come in the morning :) 
- AOB
    - Please remember to register for both CodeRefinery team meetup and NeIC AHM separately! Reminder e-mail coming later today to those that have not registered. 
    - Lots of good discussions and connections from IRSC and RSECon, summary will follow 

## 2026-09-07

Attending: RD BT BL HM FR MJ MM TP SR DI

* CR/NeIC meeting in Copenhagen
  * Attending: RD, FR, Saska from UH, TP, MJ, BT, BL, DI?
  * CR and NeIC have two different events with different registrations.
  * NeIC provides hotel, CR doesn't book for you, but pays for it.

* Workshop in two weeks
    * KIT will have a in-person room also in week 2, so would like exercises update
    * Instructors: please update the list of exercises (also for week two) on the webpage: https://coderefinery.github.io/2026-09-22-workshop/exercises/
    * BT: AI lesson being updated (meeting this week to decide changes, hopefully most can be applied next week)
    * FR: Adding gitlab tabs
    * We went over the workshop spreadsheet and verified all instructors (except day 5 morning who weren't represented) gave a thumbs-up for "going OK".
    * Helpers still need a bit of thought, but we have some and can find more later.



## 2026-08-31

Attending: FR, EG, JR, MM, OT, BT, JM, BB, SM, RD, SW, SR, HM, MJ

- Working group status: 
    - WIP: Social coding: 
        - SR started the new licensing lesson gronded on EU law
        - PR in preparation
    - WIP: CodeRefinery publication: Looking for suitable journal and brainstorming focus
    - WIP: AI assisted coding: 
        - discussed changes, not implemented yet, issues were added (https://github.com/coderefinery/coding-with-ai/issues/17)
        - next meeting next week, ping Bahar or meet in lesson development sessions 
    - WIP: Behind the scenes tour: 
        - getting role recordings in progress, please support Bahar if you get a request :) 
        - Making a video after the workshop
    - MOOC: 
        - technical discussions ongoing, quizzes etc
        - goal: keeping things close to current material/platform
        - Possibility: Changes to sphinx lesson: opened an issue
- Workshop status, 3 weeks to go: 
    - Instructor sessions
        - Intros done, many from outside
        - Contact Richard if you want to discuss 
        - Second set of sessions coming up this week: hands-on practice on co-teaching
        - Session 3: Everyone should join
    - Maintenance and development sessions upcoming, 
    - Registration status: 
        - 90 registrations
        - Outreach channels
            - Social media: Single posts on our different lessons: https://hackmd.io/@coderefinery/services -> Reposting workshop announcement with these every 2 days one? Open for other suggestions.
            - Officially invite AI factories? - Message to PMO and WP1 for LUMI AI Factory
            - MIMER via Ashwin
            - E-mail template: https://coderefinery.github.io/2026-09-22-workshop/communication/ :+1: 
            - deRSE event channel https://matrix.to/#/%23de-rse.org-events%3Amatrix.org?via=matrix.org&via=helmholtz.cloud&via=kit.edu
            - KIT: MM will try to make an in-person room printing leaflets and spreading them physically
            - UH: screens will advertize it for 2 weeks
            - Århus: ongoing
            - Aalto: https://www.doctoralcourses.fi/
    - Installation instruction status -> new WG lead needed! SW writes what it means and sends e-mail
        - Check full instructions on all Operating Systems
            - New task find 3 people to test the instructions on and report back: Windows, MacOS, Linux
    - Let Richard know if you would like to talk about your lesson, teaching, spirit, instructor guide, general co-teaching
- Lesson maintainer meetup on Friday, let Samantha know if interested in joining.

- Google Sheet "the one source of truth" about tasks for the autumn 2026 workshop: (link removed)

## 2026-08-24

No meeting

## 2026-08-17

Attending: EG, RD, AM, BT, DI, HM, JM, MJ, OT, SR 
Agenda and notes: 
- Quick round of intro
- FYI: Newsletter sent this morning: https://hackmd.io/@coderefinery/CR_news26
- Consortium COST action application interest? Looking for some grants to keep CodeRefinery after NeIC. If so under what topic? -> https://www.cost.eu/funding/open-call-a-simple-one-step-application-process/
    - Topic suggestions: 
        - RSE summerschool?
        - Basic RSE skills in age of AI? 
    - For now we don't have any "working group" but if there is interest we could form one (end of October next call)
    - Grant has usually 4 working groups (2 for the topic, last time it was digital research and technical professional, and 2 for outreach and comms). Reporting: it can be 2 or 3 years, end of year report. Budget can be used for schools or workshop + network meeting budget. Partners can use money for travels for visits. 
    - We can see next week if there is interest and maybe mention on zulip.
- Workshop status:
    - 48 registrations, please help advertizing, majority from Finland so far (25).
        - Q: who is the key ~~"spamming"~~ehm **communication** person at your organisation that can "amplify the message"? Tell Enrico :)
    - Instructor onboarding and practice sessions starting this week (choose one of the 2 options per sessions), everyone should attend one of the final instrutor preparation sessions (monday before each course week)
        - CodeRefinery instructor intro (session 1, alternative 1) 21/8 (EG will be there 9:00 CET) (1hr, broad intro, probably redundant for experienced instructors) 
        - Instructor practice 2/9 and 21/9 (2hr, get hands-on practice.  Experienced instructors can come help mentor new instructors.)
        - EG can get in touch and remind people to accept or reject the events.
    - Set notes watchers and helpers per day
    - Reminder to instructors to check their assignment and give ok (react to message or ask to be switched): https://coderefinery.zulipchat.com/#narrow/channel/316508-coderefinery-tools-workshop/topic/instructors/near/603394929
    - Please find times to check-in, work on lesson materials and prepare for teaching with your co-instructor and lesson maintainer (of separate) now
- Working group status: (depending on who is around, please let's do a round)
    - AI working group 26/8 11:00 CET (see calendar event)
    - Social coding: Enrico and Sabry to resume the work, and they can find a time
- LAIF WP2 lesson (internal, given by Sabry)
- LAIF + "MIMER" collaboration on AI agents (EG mentioned that RSEs are happy to be peer reviwers or any help is needed)


## 2026-08-10

Attending: MJ, BT, DP, SW, SR, HM, OT,

Agenda and notes: 
- Short introduction round 
- Working group reports
    - Social coding
        - SR working on a document and would like to meet with the lawyer soon
        - connecting to AI
        - target is to get it ready for september workshop
        - webinar in addition to workshop
    - MOOC: work ongoing with git-intro lesson, making MOOC suitable 
        - potential goal to have something at in-person meeting
    - Citable lessons (lesson updates, manuals, blog)
    - AI working group will be in contact 11.8
- Workshop status
    - Currently 37 registrations, please advertize the workshop 
        - CodeRefinery event page: https://coderefinery.github.io/2026-09-22-workshop/ including example announcement texts: https://coderefinery.github.io/2026-09-22-workshop/communication/
        - Poster: https://github.com/coderefinery/posters/tree/main/2026_autumn_workshop (you can use as is, adapt yourself or ask me to adapt it for you)
        - Example of an adapted event page from CSC: https://csc.fi/en/training-calendar/17097/
        - Feel free to reuse any texts and contribute back your own :)
    - Instructor preparations starting next week. 
        - Check your role assignment and let SW know that it is ok (see https://coderefinery.zulipchat.com/#narrow/channel/316508-coderefinery-tools-workshop/topic/instructors/near/603394929)
        - Each of the three instructor sessions has 2 alternatives, try to join at one of the options, even if you have been teaching before. 
        - Provide feedback on the training. 
        - Please find times to check-in, work on lesson materials and prepare for teaching with your co-instructor and lesson maintainer (of separate) now
        - Also check: https://hackmd.io/@coderefinery/cr_spring26_team_feedback and https://coderefinery.zulipchat.com/#narrow/channel/316508-coderefinery-tools-workshop/topic/lessons.20learned.20and.20feedback/with/582491158 for possible improvements and things to keep in the lessons
    - ...?
- Reminder to register for CodeRefinery in-person meetup (19.-21.10), registration link sent by email on 17.6: https://link.webropolsurveys.com/S/04856AB9BF171025
- NeIC AHM - GenAI lesson, anyone interested in co-teaching it with Bahareh?
    - https://indico.neic.no/event/295/ 
- CodeRefinery beyond 26
    - Steering group meeting early September -> suggestions provided
    - Social media 
        - Currently ongoing action about services + workshop
        - Next: Social media action about team (preparations during september)
    - Town hall in October?
        - 8.10 at 14 CET in Zoom?
            - not that week or week after 
            - ok, send placeholder
    - Governance charter: is ready and was accepted by Steering group and team, though it talks about CodeRefinery organization, unclear what that will be
    - ...?
- AOB
- Looking for host of the weekly meeting for next two weeks, contact SW :)

## 2026-08-03

Attending: OT, RD, SW

Agenda and notes:

- Related discussion on :
    - https://yle.fi/a/74-20237806
        Summary: talks about how europe is dependent on US companies for its data processing. LUMI can't be used for sensitive data. Google didn't have spare capacity to give to Andrea's group for the work (which we heard from the inside, too). Talks about how the US limited one of Antropic's models (but it didn't affect them directly, but makes them think).
    - AI tools in our organizations
---

What is going on within the project: 
- [NeIC news](https://coderefinery.zulipchat.com/#narrow/channel/507798-coderefinery-info/topic/NeIC.20info/near/605963909) recap and implications
- [Welcome to Uni Helsinki!](https://coderefinery.org/about/partners/)
- **Working group** reports
    - Installation instructions
    - MOOC
    - Behind the scenes
    - Citable lessons
        - [Bioschemas](https://coderefinery.github.io/documentation/reusing/)
        - [Zenodo](https://github.com/coderefinery/documentation/pull/345)
    - Data steward learner persona
    - Social coding 
    - Evita
    - JORSE paper
- **Manuals** updates
    - Lesson development
- Lesson **maintainers**
    - Meeting 4.9 -> let SW know if you want to join
- **September workshop** status
    - [Event page](https://coderefinery.github.io/2026-09-22-workshop/)
    - 29 registrations
    - [instructor confirmations](https://coderefinery.zulipchat.com/#narrow/channel/316508-coderefinery-tools-workshop/topic/instructors/near/603394929)
    - [Planning sheet](https://docs.google.com/spreadsheets/d/1sWaJdE7m9f6Ml2m-XMX-oAaoS3SjVXPEdcE2Jnhjdqw/edit?usp=sharing)
        - moved one instructor training to earlier (to give enough pre-run time before workshop), calendar invite is updated
- CodeRefinery in-person **meetup**
    - October 19-21
    - Copenhagen
    - (last ever!) NeIC AHM 21-22.10 , including a 2 hour coding with AI CodeRefinery workshop, if instructors are interested. 
    - Registration for CR meetup: https://link.webropolsurveys.com/S/04856AB9BF171025 (DL mid September)
    - Registration for NeIC AHM will open soon. 
- **Outreach**
    - Accepted talk at [First International research software conference](https://www.researchsoft.org/irsc/)  
    - CodeRefinery "services" 
        - [Social media](https://hackmd.io/@coderefinery/services)
            - Research Software Engineering - add a separate post? RSE level 0 training? Groundwork for RSE, fundamentals, something
            - RD: I gave all a read and I say "good to go" and "just what is needed".
        - Blogpost WIP
    - CodeRefinery team credit
        - WIP with Vilma 
- What will CodeRefinery be beyond 2027?
    -> [CodeRefinery governance](https://github.com/coderefinery/governance-charter) needs work
    - Town hall?
        - intro to situation + open opinion/thought/sharing
        - good idea
- Newsletter drafting: https://hackmd.io/@coderefinery/CR_news25


## Summer break 2026-07-13 until 2026-08-03

:::danger

Summer break during July

:::

---

## 2026-07-06 Summertime

Attending: RD BT

* BT's video about how teaching works (what's needed)
* Going over the instructor training material (brief discusion, will read async and give feedback)
* Meeting ended early



## 2026-06-29 CodeRefinery and NeIC

Attending: AM, SW, JM, RD, BT

- Sharing the news as written here: https://coderefinery.zulipchat.com/#narrow/channel/507798-coderefinery-info/topic/NeIC.20info/near/605963909
- NeIC and CodeRefinery
    - CodeRefinery currently still follows NeICs project model: PPS 
        - NeIC provides training in the PPS model
        - Alternative model is in place via Governance document which has been accepted by the steering group of CodeRefinery3
    - SW as project manager has weekly meeting with NeIC project owner: support and guidance
    - SW has monthly meetings with other project managers and owners: experience sharing and project development
    - SW has quarterly meetings with Steering Group: report and guidance
    - CodeRefinery uses NeIC indico for workshop registration management
    - NeIC provides possibility for team to further develop via Carpentries partnership and PPS training
        - Both still available for 2026, Carpentries until summer 2027
    - NeIC funds visit to conferences for team members
        - though not much used currently
    - NeIC funds yearly CodeRefinery face to face team meeting 
        - though many team mebers also used own funds already
    - NeIC gives us a formal collaboration agreement that our organizations signed to commit to providing your time to the project
        - unclear how problematic not having an agreement can be
- CodeRefinery has governance in place: https://github.com/coderefinery/governance-charter/blob/main/governance-charter.md
   - Needs some updates and  implemenntation plan. Anyone interested in preparing it for steering group review? Including  coming up with 'what do we need as a community from our organizations' for successful collaboration? 
   - Add your initials here: SW, ...


- What are your thoughts, worries, ideas?
    - Governance: Without active funding, how does it work? Indico replacement etc
        - Add section to governance charter on risk and mitigation
    - Without funding for face2face: Merge with Nordic-RSE (or NoBSC)!
    - People in CR already are in-kind: Not much changing for them
    - Though coordinator could be a risk, and indico
        - Getting new tools approved is difficult by organizations (if we were to find a new tool that suits our needs: support for multiple event managers from different organizations)
        - Indico may be possbile to keep as Nordic collab, we will beg!
    - Keep an eye on other risk factors too: domain, Zulip etc. 
    - Can we do CodeRefinery domain renewal now? Current expires in Feb 2027
    - What of these renewals etc can we frontload to now?
    - Collaboration agreement: forces people to same page, shared vision
        - Benefit to keep that going is seen in team
    - Have something to agree to, benefits clear, something to "sign", 
        - Make in-person classroom support a benefit of being part of it?


- What can we do now to make collaboration as easy as possible in the future?
    - Implement lesson maintainers and clarify their roles
    - E-mails with placeholders to predict future schedule is good, few months before the event
    - Combination with other meetups for in-person meetings

- Lesson design, instructor roles etc manuals are being updated
    - RD will share on chat once things are implemented
        - https://coderefinery.github.io/manuals/lesson-philosophy/
Biggest new page, the "lesson philosophy" page that says "what makes a lesson a coderefinery-style lesson"

- TODO: transfer https://hackmd.io/6QWrlXY5SkOqHS784EbsbA (CR wokrshop and materials definition) to manual 

Hosts for 6.7: RD, 13.7: XX
       


## 2026-06-22 Lesson maintainer

Attending: RD, JH, OT, BT, MJ, JM, SW

- Reminder to please join the extraordinary NeIC meeting tomorrow, if you can. (Don't worry if you cannot, content will also be distributed aso in written format afterwards)
- Short intro round and welcome to Julia and Marit from Uni Tromsø <3

> See also Carpentries maintainer handbook: https://docs.carpentries.org/handbooks/maintainers.html, and https://carpentries.github.io/maintainer-onboarding/03-communicate-contributors.html#top-ten-tips-for-managing-issues-and-pull-requests

- Share your interest in lesson maintainership: 
    * git-intro: DI, ..
    * git-collab: DI, ..,..
    * reproducible research: SW , ..
    * social coding: (RB), EG ..
    * AI coding: BT, EG, ..
    * documentation: AM, MM, .. 
    * testing: JH, ..
    * modular-code-dev: RB, ..

-> Question to all (no matter if you signed up or not): What info/training would you need to be a confident lesson maintainer?
        - expectations and know maintainer responsibilities
        - short term (everything still working, exercises) vs long term (lesson changes, topic additions)
       - Guidance on the review/approvl process
       - A short walkthrough or mentoring session
       - ...
       
- Expectations of a lesson maintainer - discussion:
    - consider stability of materials, examples, exercises still working for the workshop
    - new content often comes late before the workshop
        - as maintainer: consider to add new stuff earlier than just before the workshop 
    - most of time: making sure stuff stays stable, especially before teaching
    - maintainers can do larger changes at other times disconnected from workshop, up to maintainer when these should 

- Naming: Lesson maintainer?
    - Lesson editor
    - Curating editor
    - Manuals page: Lesson curating editor
    - Lesson maintainer: can be seen as "make sure that nothing breaks"
        - If other too, then maintainer not the right term
    - Editor: More in terms of books ("Edited volume")
    - Maintainer often used, see eg Carpentries, open source software maintainer
        - implies project lead
    - Or come up with completely different name
- Maintainer it is. 

- Maintainer related manuals pages: 
    - https://coderefinery.github.io/manuals/lesson-editor/
    - https://coderefinery.github.io/manuals/lesson-design/
    - https://coderefinery.github.io/manuals/lesson-review/
    - https://coderefinery.github.io/manuals/lesson-contribution/
    - new page planned on "spirit of a CodeRefinery lesson"
        - An answer to "can this be a CodeRefinery lesson", how does it differ from other lessons (Carpentries, uni etc)
            - > See also XX 
    - Checklist for "what every CR lesson should include"?

> Not discussed: 
> - Additional Maintainer page? (current: https://coderefinery.github.io/manuals/lesson-editor/)
    - Role requirements
        - Knows lesson (and its history) well
        - Responsive and welcoming for issues and PRs
        - Know how the lesson pages are built, basic syntax
        - ...?
    - Duties
        - Update lesson issues/PR and merge/remove/clarify?
        - Instructor guide check?
        - Keep CITATION.cff up to date? and publish to Zenodo
        - In contact with instructors before workshop?
        - ...?
> - Maintainer workshop(s)/onboarding? Half-yearly maintainer meetup, after each workshop?
> - Credit to maintainers? Where?
> - Suggestion: Lesson maintainers to introduce their lesson at CR meetup in October. Short overview, where it is now, challenges & opportunities


- AOB
    - Workshop planning doc: https://docs.google.com/spreadsheets/d/1sWaJdE7m9f6Ml2m-XMX-oAaoS3SjVXPEdcE2Jnhjdqw/edit?gid=485665383#gid=485665383
        - Open role: Bring your own code / support session coordinator
    - Onboarding
        - Welcome message in Zulip
        - Manuals page 
        - Zulip
            - What is the octopus?
            - Upvote / Triangle 
            -    
    

## 2026-06-15 Ambassador meeting

Attending: SD, BT, MT, MM, Avi, SW, RD, TP

- Welcome
- Introductions
- Reports from other events/initiatives
    - NHR Summerschool: 15 people, with lessons from CodeRefinery (documentation and testing), self evaluation of teaching too fast and maybe not clear enough, used Sphinx lesson template, was liked, nice to not have to prepare whole material, still adjusted to present in slightly different way, would prefer to do this in continuous way, liaising with MOOC team about it; learned: when teaching be clear about changing topics. demographics: people think they know more than they actually do; demand for lesson prep work should be spread about multiple weeks, not the last moment.
        - Comment: Put up times and distribution early to make possible to prepare early
        - We are learning to do assignments early on. 
    - Nordic-RSE: 90 people registered, happy to see community grow
        - easy for members to contribute and communicate
        - busy organizers, event went smoothly
        - various session topics were liked
        - presenting poster was good experience, good insights, interest in becoming instructors
- Open Questions, discussion
    - NeIC AHM/CodeRefinery meetup
    - Workshop preparations
    - Description page in manuals about to "spirit of a CodeRefinery lesson" -> RD will work on this
        - Going through manuals as open task
        - Lesson development section exists but old
        - RD wants to update workshop template
- Wrap-up

## 2026-06-08 Team meeting

Attending: SW, DI, JH, SR, AM

- Autumn workshop: 
    - Anything we should discuss before setting roles and opening registration?
        - Format, timing, extra sessions... ?
- NeIC+AHM (internal planning meeting on Friday 12/6, more news will be shared via e-mail soon)
    - Nice to optimize for in-person and team activities and less technical
    - Is there something we want to do:
        - Hackathon like activities in teams / pairs.
    - Is there something we do NOT want to do:
        - Do not spent time on planning for work which never gets executed.
    - Other ideas that were pitched:
        - markdown to HTML conversion
        - lesson structure:
            - Perhaps more suitable as an internal seminar / instructor training?
        - agentic AI workshop for the whole NeIC:
            - AM: happy to contribute.
- [EVITA call](https://www.evitahpc.eu/public-calls/) for modular training material proposals slightly delayed, however the guidelines has been released. Questions:
    - Will the final date be postponed? 31 July can be hard for some.
    - Is there any CR lessons suitable from this open call accordining to [EVITA CQF course list](https://www.evitahpc.eu/wp-content/uploads/2026/06/CQF-course-list.pdf)?


## 2026-06-01 Team meeting

Attending: BT(host), AM, SR, RD, OT, HM


Reminder: 
1. Please provide your availability for full team meeting in June: https://coderefinery.zulipchat.com/#narrow/channel/215460-coderefinery/topic/team.20meeting/near/596671539
1. Share your interest in roles for the next workshop: https://coderefinery.zulipchat.com/#narrow/channel/316508-coderefinery-tools-workshop/topic/Autumn.202026.20CR.20workshop/near/598259190 
1. Share your interest in lesson maintainership: 
    * git-intro: DI, ..
    * git-collab: DI, ..,..
    * reproducible research: SW , ..
    * social coding: (RB), EG ..
    * AI coding: BT, EG, ..
    * documentation: AM, MM, .. 
    * testing: .., ..
    * modular-code-dev: RB, ..
-> Question to all (no matter if you signed up or not): What info/training would you need to be a confident lesson maintainer?
       - know maintainer responsibilities
       - Guidance on the review/approvl process
       - A short walkthrough or mentoring session
       

FYI: 
- Dates for CodeRefinery in person meetup fixed to 19.-21. October in Copenhagen, Denmark
    - Starting with Lunch on Mon 19.10, afternoon: team work (&dinner? - TBD)
    - suggested topics for meeting agenda:
       - Break into groups and work on issues with a fresh perspective after the autumn workshop.
       - Consider separate, more focused and detailed workshops/ seminars/ sessions for the most popular topics.
       - Discuss adding, removing, or improving lessons based on attendee reviews.
    - Tuesday 20.10: full day team work including breakfast & lunch (& dinner? - TBD)
    - Wednesday, 21.10: Morning activity, end before lunch
    - Starting Wednesday with lunch is NeIC AHM (we have another half a day for project discussion there), please attend both, if you can
    - Practicalities e-mail and registration coming soon

Discussion: CodeRefinery GitHub organization now has two teams: [Workshop contributors](https://github.com/orgs/coderefinery/teams/workshop_contributors): write access to all lesson relevant repos
and its "child": [NeIC_team](https://github.com/orgs/coderefinery/teams/neic_team): same rights as "parent" + all repositories write access
    
    1. Please check that YOU have the correct rights you need for your role in CodeRefinery
    2. What to do with CodeRefinery organization members that currently do not fit any of above team (mostly previous helpers and earlier team members)? Through organization membership they currently have "all repository read acces".
    
Open TODO: Write something for manuals, help welcome - contact SW :)
      - What exact help is needed?
    


## 2026-05-25 Open discussion

Attending: RD, EG, DI, JH

Please provide your availability for a full team meeting in June: https://coderefinery.zulipchat.com/#narrow/channel/215460-coderefinery/topic/team.20meeting/near/596671539

- Sign-up for lesson maintenance interest: 
    * git-intro: DI, ..
    * git-collab: DI, ..,..
    * reproducible research: SW , ..
    * social coding: (RB), EG ..
    * AI coding: BT, EG, ..
    * documentation: AM, MM, .. 
    * testing: .., ..
    * modular-code-dev: RB, ..
- No notes
    


## 2026-05-18 Open discussion

Attending: FR, SW

- FYI: Bahar will bring a CodeRefinery poster to Nordic-RSE conference :tada: 
- FYI: Potential possibility to team up with CSC HPC experts for hackathon on RSE & performance optimization for HPC, more on this later


---

- Lesson editors/maintainers
    - https://coderefinery.github.io/manuals/lesson-editor/
    - Monthly lesson specific meetings? Once per month, every second Monday of a month?
        - Could start with every lesson maintainer introducing their lesson, challenges
    - Sign-up for interest: 
        * git-intro: DI, ..
        * git-collab: ..,..
        * reproducible research: SW , ..
        * social coding: (RB), ..
        * AI coding: BT, ..
        * documentation: AM, MM, .. 
        * testing: FR, ..
        * modular-code-dev: RB, FR
        * Installation instructions: 

## 2026-05-11 

Attending: RD, JH, MM, BL, BT, SW

- GitHub CodeRefinery organization roles, who should have what rights?
    - Separation of lesson repos from other stuff? -> 2 organizations?
        - We have already:
            - https://github.com/coderefinery
            - https://github.com/cr-workshop-exercises
                - Learners should not appear in the main CR repo, should be easy to reset
    - Member types: 
        - Organization member
            - general rights?
            - teams rights?
                - **NeIC team**
                - **Collaborators** (active instructor, or chance they will teach, access to all lesson repos)
                - maintainers
        - Outside collaborator
        - Owner
    - Default permission for all org members: Read-only or also push rights?
        - Aalto: team for maintain access
    - Instructor experience: Nice to fix things directly, but also ok to make PR. More efficient to have access early on. 
    - Agreement on self-push vs PR, intention was that someone else should look before merge
    - RD: my idea: make team `neic-staff` and `staff`, `staff` gets write access to all lessons/manuals/etc.  `neic-staff` gets write to important user-facing stuff such as coderefinery.org.
        - "Projects base permissions"=write is the main setting to be updated.  This means all members can write to every repo.  Change to "read" and then we *have* to use teams.  All else looks good.
    - Policy? -> Add instructors as collaborators when instructors are set
    - PR first, self merge when approriate
    - Document how to get added to the team, how to get acknowledgement

- [Post workshop survey](https://github.com/coderefinery/2026-post-workshop-survey/blob/main/README.md)
    - Open tasks: 
        - MM is interested, SW to check about sharing, done and shared
        - move data to lesson issues, SW
        - Blogpost, SW
- Lesson editors/maintainers
    - https://coderefinery.github.io/manuals/lesson-editor/
    - Monthly lesson specific meetings? Once per month, every second Monday of a month?
        - Could start with every lesson maintainer introducing their lesson, challenges
    - Sign-up for interest: 
        * git-intro: DI, ..
        * git-collab: ..,..
        * reproducible research: SW , ..
        * social coding: (RB), ..
        * AI coding: BT, ..
        * documentation: AM, MM, .. 
        * testing: .., ..
        * modular-code-dev: RB, ..



## 2026-05-04

Attending: RD, DI, BT, HM, SW, HF, AM

- GitHub permissions: 
    - Create teams -> SW
        - Staff
        - Instructor team
        - Learner team
    - Write in manuals -> SW (proposal: new page  /github-organizations, toctree under "About CodeRefinery", make sure linked from the onboarding page)
- Peek into post workshop survey answers
    - Same analysis as for last survey: https://coderefinery.org/blog/2024/08/10/post-workshop-survey/
    - Collect topics for potential seminars
    - Add lesson related things as issues
    - Videos: what to do in future? raw vs processed
        - AM: Working on a more automated process for Mimer, LLM to go last mile, will update when ready
        - Tell instructors to say some codeword?
            - Easy to forget
            - Weird
        - Instructors may want some parts to be removed before published
    - Surprise about time saved, people say few hours, but other answers suggest more
        - Difficult to quantify



## 2026-04-27
Attending: RD, BT, DI, HM, AM

* next workshop in Septmber
    * Same coordinators as before, DI as registartion and EG as instructor
    * Instructor training times (RD):
* Lesson editors?
    * https://coderefinery.github.io/manuals/lesson-editor/
    * These are people who would be overseeing contributions and instructor onboarding for the lessons
    * Proposed editors:
        * git-intro: DI
        * git-collab:
        * reproducible research:
        * social coding: RB
        * AI coding: BT
        * documentation: AM
        * testing:
        * modular-code-dev: RB
    * How to enforce the role of the editor?
        * Use Github teams (see below)?
        * Use [.github/CODEOWNERS file](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)?
* Github teams for repo permissions?
    * Different teams under the organization
        * Staff team (almost full access to everything, official collaborators, admin/maintainer access on repos)
        * Instructor team (write access to the lesson repos, workshop repos, other frequently updated places?) - anyone who is teaching with us or other close help for workshops.
        * participant teams (for git-collab, in organization cr-exercises).
    * we ask SW
* Date for Python for SciComp
    * We should try to decide this soon but can't do it now.


## 2026-04-20 Working groups

Attending: SW(host), DI, SR, BL, EG, BT, RD, HM ...

Project plan, FYI: https://github.com/coderefinery/reports-and-proposals/blob/main/phase-4-project-plan/CodeRefinery-phase-4-project-plan.pdf

- Existing working groups: How did you organize the group? What would you do differently next time?

- Open topics from active working groups; what do you need to proceed?
    - Social coding - SR
        - plan: talk with an expert as supplementary material, focus on AI
        - wants to continue
    - :tools: Data steward - SW
        - in progress with Tampere data steward course
        - EG: maybe this will turn into an open source book? "Data Science for Data Stewards" 
    - AI lesson - EG
        - AI lesson exists now :)
        - Being updated tomorrow since I have a workshop on Wednesday...
            - more compressed
        - Things are changing rapidly
        - Lesson dev will continue after summer
        - good for raising awareness
    - :arrow_right: Advanced git - SW 
        - moved to Carpentries community (?)
        - would be good to to have something under CR too
        - we could revisit 
    - TTT/ instructor prep - RD
        - Went well, awaiting next cohort for small modifications.
        - No separate TTT at this moment, but small sessions before workshop
        - Continue small updates
        - Most important: set dates for the onboarding and practices early
        - Lesson template is used much
            - Workshops on how to use?
            - SR would have a place to show it again
            - How to give credit to CR 
        - Lesson for other project people about "things we have available" , invite to workshop, share about lesson template
        - TTT could provide certificate, including teaching
            - people could use it for their portfolio
            - Could be formalized? and get an official certificate that lecturers/academics can use in their careers
        - Also helpers could get certificate (they can ask for it), separate from instructor
        - RD can always be invited to give a talk about our setup and things available
    - :tools: More R to lessons - SW
        - issues created, some done, others open
    - done - AI info boxes - EG
        - EG: I don't remember what this is about :sweat_smile: 
    - :tools: Citable lessons - SW 
        - DOI per lesson done (manually)
            - automation
            - metadata
            - mention more prominently
    - MOOC - AHM
        - stuff already there on test platform
        - continuing
    - Install instructions - RD
        - interactive chooser for finding what to do as participant was presented as prototype
        - do we still think the chooser is a good idea?
        - Could still pilot it for next workshop?
        - Keep thinking about it
        - 

- Ideas for new working groups? Cannot do all, so just a collection for now.
~~    - Behind the scenes tour (from last round, did not have a lead)~~
    - CodeRefinery info package (presentation/poster/video/social media posts/places to present..?)
        - https://zenodo.org/communities/coderefinery/records?q=&l=list&p=1&s=10&sort=newest
        - https://github.com/coderefinery/presentations
        - Short posts for social media of stuff we have available (text + image)
    - Lesson contribution guide + lesson maintainership process
        - https://coderefinery.github.io/manuals/lesson-contribution/
    - Event page template update
        - https://github.com/coderefinery/template-workshop-webpage/
    - CodeRefinery workshop definitions & what can be hosted: 
        - https://hackmd.io/@coderefinery/CR_def
    - CodeRefinery JOSE paper
        - https://jose.theoj.org/
        - Citable reference for the project and workshop
    - EViTA submission of CR lesson(s): interest: BL
    - TTT (see above)
    - LEsson template and sharing about it
    - ..


- Active working groups with lead: 
    - Social coding - SR
    - Data steward - SW
    - AI lesson - EG
    - Mooc - AVM
    - Install instructions - RD (unless someone else wants)
    - Evita -  BL
    - Behind the scenes tour - BT
    - JOSE - HM

- What's next?
    - SW will reach out to working group leads about proceedings for the working groups

## 2026-04-13 Ambassador meetup

Attending: SW (host), MT, JH, FR, SR, VH, BT, OT, RD, TP

- Welcome
- Intro round
    - Connection to CodeRefinery
    - What would you like to get out of this meeting?
        - Catching up :) 
        - Reconnecting
        - Learning 
- News from the project
    - Spring workshop
        - any questions/feedback?
    - Working group updates 
        - see https://hackmd.io/W4VDMDiWQ4eiyZ9Xk9hVzw?view#CodeRefinery-working-groups-updates
        - any questions/interests? (add your initials to the Working group you are interested in)
- Questions to you: 
    - We heard that some organizations cannot share info about workshops that do not include their organizations logo, is this an issue for you?
        - What channels? mailing lists, info screens, 
        - Should not be an issue for uni, non-profit, free
        - Libraries seems to be a good way to go (mailing list)
        - Piggybacking on existing projects, not send own -> offer as something good and free
        - Offer to give something (name on website, logo?)
        - Bulletin board vs official e-mail : different expectations/news
        - internal channels to share about special issues/conferences, chat?
        - infiltrating chats etc :) 
        - careful with too many e-mails to same people from different channels
        - "talk about it", make easy to show, share internally, offer them something
        - share also what we do beyond the workshop
        - suspicious about free stuff, make them pay?
            - classroom as paid option with extra 
        - make clear that people understand it is publicly funded
            - website, event page
        - > Actionpoint for SW: Make possible to add logo/name for supporters
        - > Actionpoint for all: Share wherever you can, check inofficial channels, chats, boards etc
        - > Actionpoint for SW: Working group for info package
    - Any topics that it is hard to find materials/courses about, that would fit the CodeRefinery project?
        - (from chat) Security for research software
        - (from chat) LaTex
        - performance problems: profilers (some good resources from LUMI, missing semester in CS), wrong data layout
        - intro course on HPC: general -> Aalto HPC kickstart: https://scicomp.aalto.fi/training/scip/kickstart-2026/
        - intro to software design, philosophies etc
        - > Actionpoint SW: Check feasibility, linking of materials/events we know of
- AOB
    - Maintainathon happened in January for the CAA [Special Interest Group for Scientific Scripting Languages in Archaeology](https://sslarch.github.io/), next year they would like to extend the event to more associations and groups (contact Matteo if you are part of some group that would like to join this effort)
        - Also created a page of resrouces for the event which is super useful https://sslarch.github.io/maintainathon/resources.html


## 2026-03-30 Workshop wrap-up

Attending: SW (host), EG, RD, BL, FR, IP, BN, AV, OT, EP, HM, MM, PHL ...


:::info
- Please fill your feedback before the meeting: https://hackmd.io/@coderefinery/cr_spring26_team_feedback
    - Thank you <3
- Participant feedback summary: https://hackmd.io/@coderefinery/part_feedback_ws0326
:::

Well done everyone! :) 
- successful workshop: 740 registrations, good engagement on notes
    - positive feedback; all "to improve" things are minor and can be fixed

Any comments/feedback on: 
- onboarding?
    - instructors
    - helpers
- Teaching experience?
- overall organization?
    - meetings
    - communication
    - freedom

Comments: 
- Lesson maintenance: too many cooks/views with small tweaks? one vision?
    - > Lesson maintainer/sprint
- Value in live workshop
- Classroom
    - low attendance, but happy
    - offering lunch?
    - communication important
    - depends on people, juniors motivated
- instructor onboarding
    - some overall picture info
    - instructor coordinator is full time job!

- Some points to pick up from feedback: 
    - co-instructors! <3
        - pairing junior & senior
    - classrooms
        - "hands on workshop" vs lecture/demo
            - discussion
            - exercises
            - feedback
            - problem: software installation
            - Modular code dev 
                - could be redeveloped?
            - Social coding
            - Reproducible research
            - Could be redeveloped to make engaging and doable
                - more like day 3 of day 1
                - advanced exercises
                    - clear marking
    - Content and timings, red thread; exercises
        - Short overview of week 2 in week 1 (before the workshop?)
            - Tease week 2 topics end of week 1 lessons
        - instructor plans shared with participants/helpers
    - Clear learning objectives & prerequisites for each lesson
    - Test yourself for each lesson?
        - helping people figure out which day is interesting
            - We do this now via daily email, could do interactively
    - One exercise repo for workshop?

Comment: 
- some sessions could have ended earlier (2 hour afternoon too long?)
- very intensive workshops (8 hour days) vs "half day"
- format good now 10-12 & 13-15; feels like full days
    - do full days with shorter lessons
        - Goals of the lesson to show where to look

Question: 
    - statistics of lesson material access -> we collect with plausible


## 2026-03-23 Workshop check-in

Attending: SW (host), EG, TP, RD, SM, FR, BB, BT, DI,..

- All ready to go for week 2?
    - Any open PRs to review? nothing at this moment
    - Reminder of the 5 min intro reservation for morning sessions and 5 min outro for afternoon sessions.
    - For those lessons that do not have any exercise time, please reserve some time with silent stream for classrooms to discuss the discussion topics that others will do in the notes. 
    - For those with exercises, clearly state what tools are needed to be installed.
- anything you would like to discuss?
- ambassador meetup next week

- views/notes editors during the workshop. 
    - anyone: write in chat how many people you see on notes/stream in between during the lessons 

FYI: Autumn workshop dates: September 22.-24. and 29. - October 1., 2026
- Survey for in-person meetup in autumn (place: Copenhagen)

## 2026-03-16 Workshop check-in

> no notes


## 2026-03-09 Workshop pre-meeting

Attending: DI, NL, RD, BT, BL, FR, SW(host),

- Exercise list
    - Please update the links to the exercises you plan to go through during your session asap, latest by Wednesday (you can mark as preliminary too)
- Installation instructions status?
    - PR coming for "interactive page finder" as second option
- AI lesson status?
    - converging, more stuff than time allows, interactive
    - nothing to install
    - hot topic
    - difficult to give advice
    - connection to other lessons: version control, code review, testing 
- Lesson updates
    - Pull Requests: Ask your co-instructor for review; if the change has been discussed before and you checked spelling and lesson flow yourself, you may also self-merge. For others, please use Zulip chat (lesson specific topic(https://coderefinery.zulipchat.com/#narrow/channel/136238-lessons)) to ask for review. 
    - Need for further discussion sessions? PLease reach out :)
- Check settings about who can assign reviewer, collaborators. -> SW to check

## 2026-03-02 Workshop pre-meeting

- Workshop roles: All filled and clear?
    - All ok, some "orange" ones to be confirmed (but I am sure they were)
- Instructors feel ready?
    - [Exercise list](https://coderefinery.github.io/2026-03-17-workshop/exercises/) up to date or in progress?
        - Frankie will talk with Michele and submit a PR
        - Anja will talk with Luca and submit a PR
        - Nguyen to check with Diana and when they meet they can prepare the shared repositories for day 3 exercises
    - Installation instructions for your session up to date?
        - Enrico to ping Luca, but things should be fine.
    - AOB
        - Coding with AI lesson update + idea for a "train the trainers" with https://missing.csail.mit.edu/2026/agentic-coding/
            - AVM: Initial sketch for a lesson here (suggestions welcome): https://github.com/mimer-ai/agentic-101/issues/1
        - Motivating people to come to the installation sessions with chocolate.

## 2026-02-23 Team meeting

Attending: ST, SW, EG, RD, BL, ETH, MM, BB, LF, DI, YW, OT, TP, BT

- Workshop roles :
    - Helpers needed for Documentation 25.3 morning
    - Always nice with >1 helper for all sessions, please add yourself, if you have time!
- Workshop onboarding/co-working sessions, hosts and needs?
  - Lesson maintenance / development: 
      - AI lesson development (EG)
          - we work async and meet again 2nd of March (https://hackmd.io/@coderefinery/codingwithai)
      - General lesson maintenance sessions (BL for 27.2):
          - Friday afternoons 14-16 CET , SW to send cal invite
  - Instructors
      - **Team teaching** practice, new and experienced instructors welcome! (RD): 
          - Wed 25.2 at 13 CET 
      - Final tests for live streaming, all instructors should come  (RD):
          - Mon 16.3 at 11 CET
          - Mon 23.3 at 11 CET 
      - More needed?
          - RD will contact individually
  - Notes/virtual room helpers?
      - e-mail? (SW)
  - Exercise leads
      - Onboarding session options in week March 9-13 (ask if needed in e-mail)
      - or e-mail? (SW)
  - Classroom hosts
      - Happened in January, further sessions upon request (SW)
- Installation instructions updates (LF)
  - Old way will stay available, some people want to read everything
  - New way: Interactive, answer some questions and read only what you need
      - Q: Maintenance?
          - basic JavaScript needed to update
  - Mac testers for the install instructions still needed (OT cannot install on company laptop)
  - C: anything worth highlighting on webpage?
      - difficult to make universal
      - MOve a mention of "ask for help from the admin of your laptop, if you cannot install stuff"
      - Maybe extra installation page? - in requirements for now
      - Mention that one should do the installation before the install help sessions

- Reminder to discuss after workshop: Lesson maintainers (https://coderefinery.zulipchat.com/#narrow/channel/215460-coderefinery/topic/lesson.20.28main.29.20editors/with/574945227) -> Please share your thoughts in chat!

- Aalto: Planning a "Reproducible machine learning / ML best practices" in April
    - Content: For learners after intro to ML/DL; not tool specific; making life easier once they start using what they learned about ML/DL: configuration/dependency management, handling hyperparameters and runs, constructing code in a way to test parameters
    - Simo leading content, Enrico leading
    - Will be open - anyone else want to help teach or advert
    - Materials so far https://github.com/AaltoSciComp/ml-reproducibility-examples
    - We used CSC's NOPPE (Jupyter) so if you are not affiliated with FINLAND it is complicated to give you a notebook; you need to provide your own
    - New channel on Zulip coming soon to discuss practicalities!
    - Tentative dates: after 15/April (14+15 April there is "Practical Deep Learning" by CSC at Aalto) e.g. 22/April?

## 2026-02-16 Team meeting

Attending: BL, BT, LF, RD, BT, OT, SW, FR


- Workshop topics?
    - Installation instructions
        - being revamped (new look, instructions itself will stay) by LF
            - Idea: Collapsible sections after asking what they want/have: on event page
                - Note: when changing eventpage, please also send PR to https://github.com/coderefinery/template-workshop-webpage
        - When to test?
            - Now! No major changes in instructions coming, only setup of the page
            - Needed: Mac + Windows testers 
        - VSCode + git interaction - what is the intention for the setup?
            - Part of the problem: too many ways
            - What should we suggest?
                - Goal: Workshop webpage: Answer some questions and be guided to install instructions related to your choice
        - LF will prepare draft to show in future meeting
        - Testers: Report problems via issues or bring up in chat
    - More maintenance times?
        - Yes, SW to send cal invite
    - Do we have guides for being a notes helper?
        - https://coderefinery.github.io/train-the-trainer/collaborative-notes/
        - https://coderefinery.github.io/manuals/notes-manager/
        - https://coderefinery.github.io/manuals/hackmd-mechanics/
        - Check also previous workshops q&a
    - Instructors and other roles: Most fixed
- Post workshop survey: https://link.webropolsurveys.com/Participation/Public/bc73c171-4850-43fc-a6ff-b46963fc2527
    - Say how many questions in total
    - Say they are optional
    - Typo in question 10 "10. Anyhthing else you would like to tell us about the workshop format? " (Anyhthing)
    - It takes about 5-10 min
  - All clear?
  - Anything else we would like to know from learners in earlier workshops?
  - ideas how to make it interesting for them to fill it in? email text?
- Possibility of adding UH-RSE as official partner
    - SW to call separate meeting after March workshop

## 2026-02-09 Team meeting

Attending: OT, EG, RD, BL, BT, DI, SW, 

- News from AI lesson development team 
    - Work continues at: https://hackmd.io/@coderefinery/codingwithai
- Lesson contribution guidelines: https://github.com/coderefinery/manuals/pull/280
  - anything missing?  
  - looks good to us, EG can do final pass and merge.
- RD: Can someone help connect me with everyone that should be part of "new instructor onboarding" for this time?
    - We had a meeting two Fridays ago. 
    - EG to send calendar invites for the date + session for instructors, invite for all
    - RD a 2 hours session about teaching philosophy/practice as well as instructor setup etc e..g
        - 25th Feb morning or afternoon both good
        - 27th Feb morning or afternoon both good
        - Monday 2nd/March morning or afternoon.

## 2026-02-02 Open chat

Have fun :) 

## 2026-01-26 Workshop status and preparation

Attending: RD, FR, MM, BT, DI, SW, LF, IP, BL, OT, AM

#### March 2026 workshop interest sign up

> add your initials below with your full name and sign up which things you would be **interested in** (and have time for) at the March workshop, mark one as high priority interest by **writing your initials in bold**. (You have to sign in/register to edit) DL for interest registration is end of this week, 30.1.26)
> All dates and times for the sessions can be found on the [event website](https://coderefinery.github.io/2026-03-17-workshop/)

> SW (Samantha Wittke), MM (Michele Mesiti), YW (Yonglei Wang),  BB (Blazej M. Baczkowski), FR (Frankie Robertson), LF (Luca Ferranti), IP (Ina Pöhner), BT (Bahar Tasdighi), BL (Bjørn Lindi), TP (thomas Pfau), SM (Susa Merz), NL (Nguyen Luong), PHL (Patricia Hernández León),  HM (Heman Myneny), AV (Anja Virkkunen)

### Day 1 17/03
- intro to git: IP, SM (if needed BB)

### Day 2 18/03
- git intro continued: HM + BB (if needed IP, FR, OT (from sheet)) 

### Day 3 19/03
- collaborative git: OT + NL (maybe Diana, if needed PHL, FR, IP, BB)

### Day 4 24/03
- reproducible research: TP + LF (if needed EG)
- social coding: BL + SM (if needed EG)

### Day 5 25/03
- documentation: MM + FR (if needed TP)
- Coding with AI: EG + BL (if needed LF)

### Day 6 26/03
- modular code development: TP + FR (if needed, MM)
- automated testing: LF + AV (if needed TP, MM, FR)


### Other
- shell crashcourse: MM, FR
- virtual help room: MM, FR, BT
- notes helper: MM, YW, FR, BT, IP, BB, PHL
- installation help session: FR
- streaming:
  - shell crashcourse: JR
  - Day 1: JR, PHL
  - Day 2: JR, PHL
  - Day 3: JR
  - Day 4: JR
  - Day 5: JR
  - Day 6: JR
- classroom host: 
- classroom helper: YW
- mentoring/coaching:
- install instructions update: LF
- lesson maintenance: SW, MM, FR, BT
    - whatever is needed, I am available: FR,
- not sure what, but I'd like to help: BB, OT
- Backup only, mostly doing other things: RD

---

- Workshop status
    - AI lesson instead of Jupyter
    - March 17-19 and 24-26, 2026, 10-12 & 13-15 CET
    - Event page: https://coderefinery.github.io/2026-03-17-workshop/
        - please check and let us know if there is any outdated info to be found.
    - Registration: https://indico.neic.no/event/291/ (please register if you join in any capacity!)
    - [Workshop poster](https://raw.githubusercontent.com/coderefinery/posters/refs/heads/main/2026_spring_workshop/workshop_poster_march25_CET.png)
    - Classrooms: see classroom sheet
    - Instructors: see role schedule 
    - Other roles: TBD based on above sign-up
    - Install instructions update (RD&LF)
        - general, LF will work on this based on the discussion at the kick-off
        - AI stuff
    - Exercises
        - > Maintenance sessions?
- Lesson development/maintenance meetups (time to work on open issues, lesson testing, exercise development, ...): 
    - Fri 30.1 14 CET (SW host)
    - Tue 10.2 13 CET (EG host)
    - Wed 18.2 11 CET (BL host)
    - Can everyone join at least one of them?
    - Hosting volunteers?
        - SW to send cal invites :white_check_mark: 
- New instructors that would like to discuss beforehand?
    - FR, BB -> RD will do a session :white_check_mark: 
    - MM would like to have prep setup
    - Setup test session will be available for everyone before the workshop
- Any feedback from learners/instructors that needs highlighting/discussion?
    - Setting expectations: director to do or remind instructors to also share about learning objectives
    - 




## 2026-01-19 Ambassador meetup

Attending: DP, RD, TP, SR, EG, DI, AM, JSJ, HF, OT, MM, SW, YW

- Happy new year! :) 
- Welcome and introductions
- March workshop 2026: March 17-19 and 24-26 2026, 10-12 and 13-15 CE(S)T
    - Classroom possibility
    - Installation instructions updates happening in working group
    - Shell crash course + install help (Wed week before, Mon before workshop)
    - Replace Jupyter with "AI assisted coding" lesson
        - Should it be something else than lesson, thinking about becoming obsolete very fast?
            - Cover more infrastructure in general, teach principles, help researchers to decide which is good infra for oneself; break the magic into what is behind; likely GitHub Copilot in VSCode
            - How effective are free tools?
                - tokens used are limited for commercial products too 
            - Working group: inform Enrico if you want to join
    - Instructors
        - need more? There is space
        - Have 2 + 1 instructors ready to teach
        - instructor onboarding with RD, streaming setup etc, more in-depth for new peolpe, 3 weeks before the workshop for new 
    - Lesson links: Documentation & Testing, Jupyter, AI -> Let's discuss with instructors, EG
    - Open House to discuss lesson issues and update -> SW
- CodeRefinery lesson editor guide to manuals coming -> role

- 10 years of CodeRefinery - any ideas/wishes for community celebration?
    - Invite people from the wider ecosystem, spinoffs etc
    - Nordic-RSE, satellite event linked there? 
    - dos and don'ts, experience exchange, pedagogical, lightweighht, historical
- Reminder: Ambassadors to website: Would you like to be named as ambassador on our website? -> Send me your name and affiliation via e-mail or add yourself to this pull request: https://github.com/coderefinery/coderefinery.org/pull/951; this will later appear as a new section here: https://coderefinery.org/about/contributors/
- Definitions from last ambassador meetup: https://hackmd.io/@coderefinery/CR_def
- AOB

## 2026-01-12 Team meeting

Attending: SW, OT, DI, RD, BT, JH 

- Happy new year! :)
- Sharing news and plans for 2026
    - CodeRefinery workshops
        - March 
            - OT: teaching
        - September?
    - Working groups
    - Team meeting (in person)?
        - Topic: Contentathon?
        - Location: ?
        - Time: ?
            - OT: not first half year
    - Outreach
        - Meet the team campaign
        - Conference submissions
            - What are our target conferences?
                - HPC/RSE done in past, but "preaching to the choir"
                - NAISS 
                - domain specific conferences
                - wherever we can reach the target audience
    - Collaborations
        - LUMI AI factory
        - MIMER AI factory
- NoBSC: https://aaltoscicomp.github.io/NoBSC/
- Next weeks team meeting time: ambassador meeting
- Also next week Monday 11 CET: Bring your own classroom info event


## 2025-01-07 Open team meeting discussion (unhosted)

## Holiday break until January 7

## 2025-12-15 Working group: CodeRefinery MOOC

Attending: 

Tentative agenda: https://hackmd.io/@ashwinvis/coderefinery-git-intro-mooc
- Introductions (if new members)
- What has been done
- What is the plan
- How to work

Other:
- NoBSC (RSE / SciComp teams) meetup in Helsinki, 2-4 february: https://aaltoscicomp.github.io/NoBSC/


## 2025-12-08 Working group: hands-on AI topics to CodeRefinery

Let's work on a dedicated document:
https://hackmd.io/@coderefinery/codingwithai


## 2025-12-01 Team meeting 

Attending: AM, OT, DI, BB, TP

- Lesson contribution guidelines: 
Please review and comment on the lesson contribution guidelines, which are a mixture of our old guidelines and an example provided by Enrico: https://github.com/coderefinery/manuals/pull/280 (some more context in the PR).
    - TP: Comments added in the PR

- Welcome to BB:
    - The next workshop? 17.-19. and 24.-26. of March 2026
    - Useful links:
        - This current doc
        - https://coderefinery.github.io/train-the-trainer/co-teaching/
        - Teaching is via Zoom and then streamed to Twitch
        - Feel free to browse the manuals and the "train-the-trainer" docs
    - What is Coderefinery: collaboration or ...?
        - A NeIC project
        - NeIC provides funding for keeping the project alive

## 2025-11-24 Team meeting

Attending: JH, SW, OT, HM, DI, SM, RD, AM ...

- Anything to share from your work or our working groups?
    - Mooc, starting soon  
    - git masterclass meeting coming up next friday, join if you want to
    - AI topics will meet Mon 8.12 team meeting time
    - R to CodeRefinery team at CSC will meet Wednesday to create issues on where to add more R to lesson repos (except modular code dev, RB working on that for now)
- Build systems course organized by NAISS (held in Nov 24, with CR partners, Nov 25 iteration called off) -> Question if it should be rescheduled to spring, look for call for instructors in chat!
    - sidenote NAISS moving to GitLab
- Python4SciComp this week
    - addition of uv in progress
- Congratulations to Ashwin for becoming MIMER AIF training coordinator!
- Congratulations also Uni Iceland is now LUMI AI Factory antenna!
- HM part of COST action paper related to research code and data sharing, we are excited to see the paper once it is out :)
- Short look at project plan (WIP but with steering group now):
    - Highlight to "CodeRefinery, in its core, will continue to focus on enhancing training in robust research software engineering tools and techniques, "
- AMs colleague working on ISC workshop proposal on teaching HPC:
    - HM interested in joining for CodeRefinery
- Streaming setup and handling: now more people at Aalto able to do it. 
    - RD can teach others how to do it (in-person preferred)
    - Erasmus+ opportunity? :) 
- Note on PEARC, new in 2026: RSE track!
    - Good place to showcase your work and/or CodeRefinery -> contact SW if you are interested in submitting something. DL in Feb26 
- Topics or Volunteers to host and prepare December meetings?
    - Mon 8.12: AI topics to CodeRefinery

---

## 2025-11-17 Ambassadors + team: CodeRefinery workshop and materials discussion

Attending: DP (EE), JH, EH, MT, OT, MM, HM, SW, DP (NO), TP, DI

:::info
**FYI:** 
- Next CodeRefinery workshop: 17.-19. and 24.-26. of March 2026, let us know if you want to bring your own classroom!
- Git masterclass discussion continues on 28.11 at 11 CET: https://hackmd.io/@coderefinery/git_masterclass_cont
- Python4SciComp 25.-27.11: https://scicomp.aalto.fi/training/scip/python-for-scicomp-2025/
    - Please advertize :) 
:::

Let's discuss preliminary definitions for:

- What materials belong under CodeRefinery?
- What “being under CodeRefinery” means (visibility, maintenance, governance)
- What is a CodeRefinery workshop?
- Who can run a CR workshop?

-> Proposal: https://hackmd.io/@coderefinery/CR_def 

For this, we disregard what is currently hosted by CR and what not and how this is set up. Some of the things mentioned are a WIP for us (maintainer, working  review system,..).

These definitions will be written into the CR4 project plan (which we can directly control).  
Everything else goes through the project owner and steering group.

Summary of the definitions: 

### When can you call your workshop, a CodeRefinery workshop?

A CodeRefinery workshop is an educational event that teaches research software skills using open, collaborative, and reproducible teaching practices. These workshops follow the CodeRefinery teaching approach, combining live coding, practical exercises, and inclusive, learner-centered instruction. Being an official CodeRefinery workshop means you gain visibility, access to shared infrastructure, support from experienced instructors, and recognition within the community, while contributing to the sustainability and quality of CodeRefinery.

### What it means to host materials under CodeRefinery

Hosting materials under CodeRefinery gives your lessons a home in the CodeRefinery project, providing visibility, infrastructure, and stewardship by the community. Materials must be open, maintainable, and aligned with CodeRefinery’s teaching philosophy, but in return, they benefit from GitHub hosting, community review, contribution support, and coordination with partners. This supports that your resources are discoverable, reusable, and part of a shared effort to promote sustainable, reproducible, and collaborative research software practices.


Comments and notes on the proposal:

From meeting (mainly comments on summary): 
- [x] - what is CodeRefinery ecosystem? -> CR website, update wording
- [x] - Definition of CR workshop very similar to Software Carpentry
- [x]     - Differences: kind of materials used (similar philosophy, CR more succint; more instructor friendly), online
- [x]     - Would a software carpentry be a CR workshop? -> Should be in summary!
- [ ] - CR hosting inviting for others to host, what kind of material? -> Should be in summary!
- [ ] - Invitation to project member organizations or others
- [ ] - Readability of summary: List as bulletpoints! rather than long sentences
- [ ] - Hosting uder CR: can be developed and tested and get feedback from large community of people
- [ ] - CodeRefinery community: How big is it, more description. 
- [x] - Format: Could other tools / formats be used?
- [x]     - If we do accept more: Have some formatting setting that we would like to be used? -> Corporate identity? Look & feel
- [x]     - More flexibility: more likely that people contribute (come  with "any format"-> get support porting?)
- [x]     - Using format is encouraged, should be interoperable!
- [x]     - from chat: I'm a bit of two minds. Sticking with one stack/approach has the benefit of L&F but also let's you become you looking "old fashioned" at some point. While allowing a large variety leads to a lot more "maintenance ballast".
- [ ] - When should material not be hosted under CodeRefinery? 
- [ ]   perhaps this "cohesion" argument could hold:
- [ ]   -  Probably, material that would be referenced in existing CR material should be hosted under CR
- [ ]   -  Material that would only reference existing CR material but not be referenced in it should not be hosted under CR 
- [x] -  Make sure that intent of this defintion, "when someone asks" vs advertizing it, is clear. 
- [ ] 

## 2025-11-10 Team meeting

Attending: BL, HM, YLW, JH

- Short meeting. Brief updates on status of events in November
- Discussion on what events are planned for first half of 2026

## 2025-11-03 Instructor debrief

-> Separate Notes document: https://hackmd.io/@coderefinery/CRfall25_instructor_debrief

## 2025-10-27 Workshop classroom debrief

Attending: YW, AM, RD, BL, MM, HM, EH, AV, AJ, JSH, DI, JSJ, EP, RL

-> Separate Notes document: https://hackmd.io/@coderefinery/CRfall25_classroom_debrief

Thoughts for next time: Breakoutroom discussion on an issue, like no shows, advertising (sharing value of in-person), etc?


## 2025-10-20 Team meeting

Attending: eh, bl, ot, rd, sw, dp, yw, sr, eg

- (A topic you would like to discuss here)
- Date suggestions for the compact format CodeRefinery spring workshop: **17.-19. and 24.-26. of March 2026** -> https://coderefinery.zulipchat.com/#narrow/channel/316508-coderefinery-tools-workshop/topic/Spring.202026/near/545549808
    - Format: 6 half days (Tue-Thu) in 2 consecutive weeks
    - Exercises: 
        - Week 1: yes
        - Week 2: not unless more time?
            - Comments: extend a bit and do exercises, exercises are good, have one simpler and one more complicated exercise, instructors need to take into account to have good exercises to do (not just a "follow the instructions"), some topics are more lecture and others more exercise -> identify which exercises were liked and keep these (exercises should be more in first part when people still have energy)
            - Extend by half an hour for week 2
            - How about the one hour break?
                - shorten to half an hour
    - Sessions: as before, but replace Jupyter with AI use in research session? "responsible coding with AI tools"
        - Enrico can provide a sceleton of his original lesson
        - Working group (see above to sign up) exists and can work however you want, contact the lead -> Enrico
- Python for scientific computing, instructors wanted: https://coderefinery.zulipchat.com/#narrow/channel/298221-python-for-scicomp/topic/2025.20run/with/545236832
    - event page: https://scicomp.aalto.fi/training/scip/python-for-scicomp-2025/ -> will also be streamed, ie classrooms may be a possibility 

## 2025-10-13 Visit from CodeRefinery project owner and working groups

Attending: mb, sw, di, jh, hm, rd, bl, eh

- Hello from Michaela
    - With CodeRefinery from beginning
    - RBs Nature article was a highlight
    - NeIC for you :heart:
        - Staff/team benefits
            - NeIC encouraging self-improvement, but NeIC still in progress of moving to CSC, funding is scarce, money is being distributed by priority
            - if you want to visit courses/conferences etc, let SW know 
            - annual development dialog possible with SW (also possible to invite MB and/or HR person), SW to send e-mail reminder, no one is forced, but it is an offer
    - Comment: in CodeRefinery it feels like things are based on community needs, not too connected to NeIC
        - always been bottom up, top down failed in other project
    - Q: What things go in NeIC report that will help get funding? Eg statistics from CodeRefinery
        - Number of registrations per coutry
        - EU level needs report on gender
        - success rate -> post workshop survey
    - CodeRefinery lastet long enough to build up momentum -> NeIC wants it to be independent and go on by itself
    - NeIC looking for/applying funding: Horizon Europe, COST, ...
    -  Comment: Please support high level networking with other unis and infra providers, like NeIC AHM/Conference
- Working groups (see above)
    - organizing work outside of workshop
    - We went through the list above


## 2025-10-06 Ambassador meetup

Attending: DP (Elixir Estonia), EG, JR, MT (Gothenburg), SW, MM (KIT, DE), RD, HM, YW, TP, OT

Pre meetup e-mail: https://hackmd.io/@coderefinery/ambassador

- Introduction round
    - Name, organisation, connection to CodeRefinery
- Autumn 2025 workshop, thank you for helping to spread the word :heart:  (~25% of people got to know about the workshop via friend/colleague, ~35% other than our own newsletter/website/mailing list)
    - numbers : ~500 registrations
        - registrations per country / per session
            * Denmark	104
            * Finland	104
            * Sweden	79
            * Germany	60
            * Norway	37
            * United Kingdom	23
            * Iceland	16
            * India	8
            * Netherlands	7
            * Italy	6
            * Argentina	5
            * Canada	4
            * Czechia	4
            * France	4
            * Spain	4
            * 3 and less: Estonia, Poland, Serbia, Brazil, China, Afghanistan, Albania, Australia, Greece, Iran, Malaysia, Nepal, Peru, Portugal, Romania, Saudi Arabia, Singapore, South Africa, Ukraine, United States, Venezuela, Zambia
        * registrations per session
            * 317 registered to attend all sessions
                * rest only certain sessions 
        * Twitch views: between 85 and 280 (classrooms are 1 view).
        * What other numbers would be interesting?
            * other ways measure engagement?
                * number certificate requests?
                * engagement in collab notes (unique IP addresses from webserver logs?)
                * % of those who opened the emails from Enrico (Enrico's outlook shows that)
        * Make more clear in ads that attending separate sessions is ok -> Could be a show stopper for some to think that they have to attend it all

    - Overview of "did not attend because" answers
        - What was the reason you did not attend the first week of the workshop? (42 answers)
            - ![image](https://hackmd.io/_uploads/H1pfoQb6le.png)
            - Ideas to serve the "i did not plan to attend": 
                - share links to materials and videos during registrtaion?
                - ask during registration how they want to attend with link to materials and youtube
            - Classroom: minimum attendance? (no for classroom hosts who attended call, in general ~6 people per helper is good, can be more, no shows)
- Spring 2026 workshop
    - dates
        - starting after easter week: 14.4?
            - Estonia: not May (too busy)
                - 13-18 april is the week of school break.. many might take vacations
            - Overlap: Practical Deep Learning at Aalto with CSC+LUMI 14&15/April, but maybe different audience
            - University of Iceland: 1–7 April easter holiday
            - Sweden (at least Gbg and Stlm): 3-10 April Easter holiday
    - format
        - short format (2x 3 half days, without exercises for part 2) vs spread format (3 half days + 6 sessions, with exercises for part 2)
            - no comment
- Curriculum and lesson development
    - Additional lesson: "AI tools in research software development" ("hands on AI")
        - will it also cover vibe coding?
            - It is all about vibe coding :D
            - "Responsible Vibe Coding for Researchers"
                - For researchers: Adding the angle of reproducibility will be important (how to deal that same prompts gives different outputs? different models/tools)
        - Google colab for data visualization, interesting to add?
        - Maybe replacing jupyter? Maybe something else?
            - Jupyter could be in documentation/ testing (after refactor), MM has some ideas.
        - anything specific about research software in AI?
            - reproducibility!
        - AI Factory also startups 
            - CR not aimed at industry, but we will not limit participation for industry people, they are welcome to join
            - EG: I think it's very good that CR content has lots of reuse outside academia.
            - EG: the "reproducibility crisis" is still an uknown issue for companies but they are realising how important it is.
- Working groups/task forces
    - Check out what we might be working on during next half year: https://hackmd.io/76jnB2v7ThKTT-X2iznebg?view#Working-group
        - DP and MM interested in joining some work :heart: 
- AOB
    - Microcredentials? In discussion at EuroCC
        - No one in call had experience
        - providing badge, HM to share slides
- Next meetup: Nov 17

## 2025-09-29 Work arrangement

Attending: HM, JR, SR, JH, BL, AM, EG, SW

- Anyone want to teach "automated testing" with JH on Oct 15? - no
- Workshop instructor debrief 3.11 (team meeting time, RD will host)
- Notes summary from NeIC AHM: https://hackmd.io/_voZ8SuSRRi846plvdZTtQ#Summary
    - Wish for more lesson planning (wrt invasion into Carpentries space) -> discussion after instructor debrief
- Open task forces/working groups for next +- half year, not all may/need to happen, self-organizing (but do reach out to SW if you want support with that) wanna join?: 
    - Installation instructions (RD)
        - EG, RD, BL, SR, HM
    - CodeRefinery MOOC (AM). See [here](https://hackmd.io/@coderefinery/CR_NeIC_AHM25#Coderefinery-MOOC) for details.
        - YW, DI, EG, HM, ...
        - [Norwegian Ai cloud report on different platforms](https://md.sigma2.no/s/kOtXo2lFa#) :+1: 
    - Core values statement (SW)
        - ..
    - Citable lesson continued; metadata (SW)
        - RD (automation), AM, ..
    - AI "info boxes" to existing lessons (EG?)
        - EG: I can at least help coordinating
        - BL
        - HM
    - R examples to CodeRefinery lessons (?)
        - HJ, AM, RB , ..
    - Train the trainer (?)
        - RD, ...
    - Behind the scenes tour (?)
        - RD, ..
    - Spring 26 workshop organization  (?)
        - EG
    - RSE training ecosystem overview for learners (?)
        - SW, ..
    - Advanced git (?)
        - RB, (all from first meetup), BL
    - AI from user perspective lesson development (EG?)
        - EG: I have it in slides form, will convert it to CR lesson
        - BL
        - AM
    - Funding scouting (SW)
        - HM (COST Action)[https://www.cost.eu/funding/open-call-a-simple-one-step-application-process/] The Open Call 2025 is open. The deadline for submissions is 21 October 2025 at 12:00 (noon) CEST. 
    - Outreach activities: Social media, blogs etc (?)
        - SW, EG
    - Community events: Ambassador calls, open house etc (?) 
        - SW, EG
    - Manuals maintenance (?)
        - RD, ...
    - Learner persona: Data Steward consideration for materials (SW)
        - EG...
    - social coding lesson updates + supplemental material
      - SR, EG, BL, ... 

- Next week: Ambassador meetup
    - Any needs/questions for them? Would anyone like to lead these meetings?
        - [x] EG: We teach what we hope is useful to you and your colleagues, but what are potential challenges that you/your colleagues are facing and are not taught anywyere? (e.g. responsible use of AI for coding)
- Oct 27: Workshop debrief with local classroom hosts (Agenda and notes here: https://hackmd.io/@coderefinery/CRfall25_classroom_debrief): 
    - Any questions for them?
        - EG: I will join later but it would be good to know:
            - [x] Presence: did people show up consistently or did presence decrease?
            - [x] Motivational factors: credits? snacks? drinks?
            - [x] Blockers: did anyone mention any blocker that prevented them to attend? (overlapping teaching/work/events/conferences...)
- AOB
      - https://coderefinery.org/workshops/request/
          - [SR] Folowup discusion with Tomasz, we need a policy on paid workshops requests.
              - What does community think?
              - Project owner/ NeiC opinion?
              - Policy
          - Cost action workshops enabled
 


## 2025-09-22 NeiC AHM

Most of the team is at the all hands meeting in Tallinn. If people want to hang out, feel free to discuss whatever you like :) 

## 2025-09-15 Week 1 workshop debrief

Attending: RD, JR, EH, DI, HM, HF, EG, SW, BL, EP, oT

- Greetings from RSECon
    - Lots of dRTP activities in UK
    - "Carpentries and CodeRefinery" often mentioned together
    - More coming soon via Nordic-RSE
- FYI: NeIC AHM: draft agenda
- Observations and feedback on week 1 
    - UiO: overall good, 15 registered, 5-8 followed, 4 helpers, followed manuals, participants quite happy to have help in room, day less questions in room, 
    - HI: really nice experience, not many attended in room , first day 3 people, then 1
    - CSC: 2 helpers, 1-3 out of 6 came, happy with on-site support
    - virtual help session seemed to work well
    - Is this a sustainable system?
        - Setup and testing help appreciated
        - Roles good for teachers to focus on teaching
        - In-person good for learning from each-other
    - Onboarding ok?
        - Good to focus
        - Learning by doing



## 2025-09-08 Workshop chat

Attending: BL, AM, DI, RD, HM, SR, SW, OT, EG

- Workshop upcoming!
  - All ready and clear what to do?
  - Contact points:
    - Main point of contact for instructors: Richard
    - Main point of contact for local classroom/team leads: Samantha 
    - Main point of contact for general stuff/director week 1: Enrico
    - Support e-mail: Samantha
    - Main document for roles overview
        - Notes manager:
            - Tue (other days bolded person in gdoc is archiver): 
                - Prepare doc with links and icebreakers: Enrico
                - During workshop clean up (move to temp archive) and adding headers, remove names/"passwords", zoom links etc: Diana
                - Check q&a content and publish to webpage (https://github.com/coderefinery/2025-09-09-workshop/blob/main/content/questions/day1.md): Enrico
        - Virtual help room: 
            - slide stating what this room is for showing at all times
    - Anyone want to help with video production?
        - Does not have to be same day, video is available on twitch for one week
        - What does it mean?
            - RD sends files
            - find and mark cutpoints in video -> yml file
            - fix automatic transcript
                - remove names
                - obvious wrong commands
            - RD produces final output and uploads to Youtube
        - RD to share how videos are processed
        - We should advertize it more!
    - NeIC AHM: please share your agenda wishes!


## 2025-09-01 Workshop chat

Attending: EH, HM, SW, JH, RD, JR, SR, DI, EG, GD

- Workshop upcoming! 
    - Any questions?
    - Undergrad outreach?
        - Not much, mostly researchers, postdoc, graduate students, RSEs
    - stats: 314 in total
     65 Denmark
     58 Finland
     52 Sweden
     49 Germany
     25 Norway
     19 United Kingdom
      8 Iceland
      4 Netherlands
      4 India
      3 or less (and > 0): Serbia, Poland, Italy, France, Estonia, Czechia, Argentina, Brazil, Zambia, Venezuela, United States, Spain, South Africa, Singapore, Romania, Portugal, Peru, Nepal, Iran, Country, Albania,
    - Plan: 
        - Day 1 in browser (focus, because eevryone can do it, but mention other options) 
            - Git-intro configuration in outro 
        - Day 2: VSCode , show possibility to go to other tools
        - Day 3: Mostly in GitHub
        - Configuration could be mentioned end of day (terminal); make clear when it is needed
    - Ask during lesson:  how they follow: VSCode, Terminal, GitHub 
    - Install instructions: What about extensions? - Not part of instructions.
    - Director: Give connection and ask instructors about the different ways
    - Exercise time: Silent stream, important exercises can be demoed after that time. 
        - Instructors: Please check that this list is up to date: https://coderefinery.github.io/2025-09-09-workshop/exercises/
    - E-mail to participants: 
        - EG will take care of sending 
        - Will ask before sending out
    - Repositories for day 3 have been cleaned up, but please check if you need to do something to them before Day 3
    - RD will send an e-mail to week 1 instructors about overall arrangement
- Discussion later: CodeRefinery vs Carpentries, beginner vs advanced -> AHM
- Installation sessions coming up this and next week, feel free to join :)
- Organizer google sheet

## 2025-08-25 Ambassador meetup

Attending: JL, HM, RD, MT, RH, GD, SW, MM

- Introduction round
    - What connects you to CodeRefinery?
- Upcoming CodeRefinery workshop -> https://coderefinery.github.io/2025-09-09-workshop/
    - Registration status
    - Outreach support
    - Questions
- Lesson DOIs -> https://coderefinery.org/lessons/reusing/
- GitLab service moving to DeIC, stays available for Nordics -> https://coderefinery.org/repository/
- Anything to share or ask?
    - For this workshop: We will also have a virtual support room in addition to the collaborative notes document (use Aalto link, same as install session & shell course + all virtual room, share details for claiming host)
    - First e-mail to participants will go out on 27.8, then closer to the workshop some short reminders on install sessions etc 


## 2025-08-18 

Attending: RD, GD, V, DH, PS, E, DI, EG.

- Instructor status: everyone has emails, stuff going well
- How do local sessions work?
    - Like watching a sports game: the stream shows stuff, you watch during the active parts and work locally during the inactive parts (exercise sessions)
    - Local learners can either ask locally or via the Notes.  Or both, if it's something that other people should know about.
- For CR staff: NeIC AHM: Regiistration deadline extended, but only few spots left. Link in e-mail. Collect topics here: https://hackmd.io/@coderefinery/CR_NeIC_AHM25
    - Is online attendance possible?  We think yes but aren't sure.
- Teaching plan example: https://coderefinery.zulipchat.com/#narrow/stream/215460-coderefinery/topic/teaching.20plan.20for.20one.20lesson/near/533972690
-  DH: feedback from libaries.  It started as more software focused, and is moving more towards reporducible research, etc.
    -  When people hear git and Github they think "not for me".  Should we do something to make CR more targeted towards them?
    -  Yes, we wolud like these people.  Also see https://coderefinery.github.io/CR-in-a-day/ which was made from CR materials.

## 2025-08-11 Open questions regarding the workshop and open discussion

Attending: EG, RD, SW, DI, JH, GD, OT, MM, HM, ...

- Workshop planning document: https://hackmd.io/@coderefinery/sep25_workshop_plan
    - Anyone want to take any coordination tasks for the workshop?
    - Instructors: remember to update the installation instructions regarding your lesson as early as possible!
- Anyone want to provide a shell crashcourse before the workshop? +- half an hour
    - RD can do it. Wed (Sep 3) , 13:00 - 13:30  (EEST)
    - MM can do second Mon (Sep 8) , 13:00 - 13:30  (EEST)
    - AP: SW update event page + calendar, installation help until 15 EEST
- Zoom room for all to join, will be added to event page
    - Zoom by KiT including "claim host" key
    - Open for all
    - Volunteers to join (especially day 6 - 1st of October ):
        - ...
        - 
- RD to reach out to instructors soon for check-in, questions etc. 
- Pyhton for Scientific Computing planning to resume very soon. EG will reach out. 
- Zulip #lessons channel vs issues at lesson repositories
    - First discuss on Zulip if its something to discuss, when things become more concrete: issue
    - For things that just need to be fixed: Direct issue/PR
    - Contribution guide coming soon :) 
    - Follow: https://coderefinery.zulipchat.com/#narrow/channel/215460-coderefinery/topic/lessons.20contribution.20guidelines/with/522192071

> YW: For the upcoming weeks, we (me, ashwin and thor) cannot attend the weekly meeting as it conflicts with the EVITA project meeting. But I will go through all notes and provide my feedback asap to the right person. :laughing: 


## 2025-08-04 Open discussion

Attending: RD, HM, OT, MM, SR, TP

* People coming back from vacation
* What do we need to tell the "exercise coordinor?"
    * Which exercises/pages we are planning on doing.  This is so that helpers and local organizers can preprare a few days early.
    * The lesson can have more than we actually do
    * Proposal: update the main schedule with sub-titles for each page/exercise block (if not obvious) we plan on doing.  That way there is a "single source of truth" that everyone can obviously see.
        * Add more of these lines to the schedule: https://github.com/coderefinery/2025-09-09-workshop/blob/e5a1ffc951d9819f2a54ece6d71726d809991aab/content/schedule.yaml#L48C1-L48C258
* MM offers to answer questions in Zoom (+OT)
    * Could we offer it as the first days on a temporary basis.  See if anyone comes.
    * We don't have to promise it the whole time.
    * To do: make zoom, add to initial communicaiton material.  Make sure to not promise too much.  HM tries to make a zoom.

## 2025-07-28 Open discussion

Attending: 



## 2025-07-21 

Attending: RB, OT, RD, SW

- RD would like to hand off things to people
    - Goal is to not do anything for the workshop except for teaching others how to do the things done before
    - Streaming; JR might be interested
    - Video processing; good to find one person or ideally many
        - RB might be able to help
        - Could be done after workshop including a workshop teaching how its done
    - Director: Managing the flow during workshop days
        - Can be decided closer to the workshop
    - Helping new teachers getting started with stuff
- RD will be around to help though

- RB: focus on lesson development and teaching and on-board my co-instructor(s)
- Teacher onboarding time will be defined by whenisgood ((https://whenisgood.net/CR25_instructormeetup))
    - RD will host the session
    - RB around to support
- OT: git intro ok
    - ToDo: 
        - Exercise preparation: 
            - check if everything is cleaned up from last workshop
        - Lessons can be changed if wished, see checklist behind spoiler in instructor section: https://hackmd.io/xM9uEFrJTSm8HnYChxHf8Q#Instructors
            - Larger checklist in manuals: https://coderefinery.github.io/manuals/lesson-review/
- Modular code dev: 
    - Want to improve: Less python centric and more interactive and possibly collaborative

- Plan before workshop: Have manuals updated and ready to go for instructors to read end of this week. 
- NeiC AHM: please register asap!
- Newsletter went out: https://hackmd.io/@coderefinery/july25_newsletter 
- Onboarding for new members (AM, GD, EH, HM, PS, AM, OT) held in June/July; materials: https://coderefinery.github.io/manuals/onboarding/
    - Any feedback?
- Manuals got some updates in roles& tools sections: https://coderefinery.github.io/manuals/
- Interest in being an instructor at upcoming workshop? -> Fill in here : https://hackmd.io/xM9uEFrJTSm8HnYChxHf8Q#Instructors
- "Bring your own classroom or team" info event?
- Instructor training needs and wishes?

## 2025-07-14 Random chat

Attending: HM, SW

We discussed about Carpentries and the NeIC AHM.
Linking also to the collection of other similar organizations and initiatives: https://hackmd.io/@coderefinery/RSE_train


## 2025-07-07 Workshop chat

Attending: SR, HM, SW, RD

- Planning status: https://hackmd.io/@coderefinery/sep25_workshop_plan
    - publishing webpage
- Instructor training
    - pilot session with RD went well 
- Roles updates in manuals ongoing
    - plan:make roles section shorter
        - practices separate page 
    - (RD) Broadcaster: manage streaming computer. 
    - (RD) Director: manage the flow of instructors between sessions. Prep people, make sure all the little things get done. A perhaps hidden but important role. Not too hard if someone just decides to go for it
    - (RD) Video producer: can be postponed
    - Instructor trainer: do training, meet people before, do practices, make sure they are ready to teach. 
    - Lesson maintainer?
        - BioNT: Everyone maintains own lesson
        - Could try: Rotating ownership (with instructor)
            - example schedule: 
                - x (~ 6) weeks before workshop - talk to earlier instructors
                - x (~ 2) weeks before - install instructions need to be ready
            - idea: issues with checklist (could be an issue template)
                - one task could be to watch the repo and PR
                - MAke this less work as possible -- i.e. an issue template
            - 
- NeiC AHM: please register asap!
- Involvement opportunities
    - instructor and coordinators important for now
    - collaborative notes helpers etc also needed
- Info event?
    - Let's get back to this in 2 weeks

## 2025-06-30 Ambassador meetup

- Introduction round
- News from ambassadors?
- News from CodeRefinery
    - Next workshop dates and possibilities to get involved
        - Dates: 
            - Git intro + collaborative git: Sep 9-11, 11:00-13:00 and 14:00-15:30 (Oslo CEST times)
            - "week 2" spread over 6 weeks Wednesdays 12-14.30 CEST, each lesson separate including exercise sessions
              - if any module of "week 2" sessions requires anything from week 1 as prerequisite, try to be very explicit about it 
            - Workshop webpage: https://coderefinery.github.io/2025-09-09-workshop/
            - Registration will open soon
            - **Bring your own classroom** (currently planning in-person classrooms in KTH (Stockholm), CSC/Aalto (Espoo), DTU (Copenhagen), HI (Reykjavík), UiO (Oslo)), wanna help out or add your own? -> e-mail to support@coderefinery.org
              - Question came up whether in the past we have surveyed the learner preference about in-person classroms. 2024 survey: https://coderefinery.org/blog/2024/08/10/post-workshop-survey/
              - TUD: contact with graduate schools was an effective way to reach potential learners
    - Apply to be community representative for the CodeRefinery steering group! -> https://hackmd.io/@coderefinery/community-elected-sg
    - We are planning instructor training, open house sessions and defining a "CodeRefinery workshop" to make use of the name clearer
        - Any thing else that would be helpful?
- Next ambassador meetup: 25.8 same time, same place 


## 2025-06-23 Open discussion

Present: BL, HM, DP, SW, 

- NRIS: LLM finetuning and GPU optimization: https://documentation.sigma2.no/training/GPU_Tutorials/2025-GPU-Tuorials-Series.html
- NRIS: HPC onboarding in October
- HI: survey planned before workshop about needs and interests

RSE: 
- NTNU: RSE group, secure data etc., legacy software without funds to update -> installing old tools
- HI: don't know, UTS: infra for researchers, EuroCC, 
- UiB: Carpentries group, not sure about other groups, climatologists: need for RSE is high, but do not know how to get; porting code etc., dealing with legacy code -> installing old tools
- IRI: gov funded, support research & academic, current focus on storage, onboarding people, some projects for porting legacy code, support for hazard simulations; national cluster + hosting danish met cluster

Reminder on community representative in steering group. 

## 2025-06-16 Open discussion
Present: RD, BL, SR, OT, PS, EH, HM

- Autumn workshop
    - We know the dates: 9-11 september
    - We know week 2 is split over six weeks
    - Workshop webpage needed (registration isn't yet open)
    - SW will communicate the details to partners once it's known
    - New teachers?
        - Reccomendations: start thinking of favorite lessons.  Read + work examples + make notes (issues) about anything that needs updating
        - Go through the current material once you find your favourite topic, suggest improvemtns. If you could contibute to soloving an issue please contribute. Participate in pull request reviews 
        - Checkout the recordings of past events. 
        - This is one video that collects various demos of the parts of the livestream teaching: https://www.youtube.com/watch?v=WjmttAniZX8
        - RD will host teaching practice 24 June 13 CEST, requset an email invite



## 2025-06-09 Autumn workshop

Attending: EG, AM, RD, HM, JH, SW (joined late)

Fixed: Week 1: Sep 9-11 2025

Requirements, wishes and reminders: 
- Survey on which day of week would be good as "seminar day" for a  spread out week 2 in chat: Wednesday
- Not every instructor needs to attend every session

Teaching interest scouting from kick-off:
- EG: anything from day 4 is fine (reproducibility and/or social coding/licensing). Also can coteach anything else for week 2 (on week 1 since I will host an in-person room).
- BL: All days are available
- GD: anything on day 1-3
- JH: days 1-4 work
- DI: anything day 1-3
- RD: anything, prefer days 1-3
- JR: Testing, documentation, social coding, git (Anything OK)
- HM: uncertain as of now but happy to contribute
- AM: depends on the schedule
- YW: at least two days will be available from my side


**To discuss and decide:**
- Workshop week 2 format
  - 3 normal workshop day sessions spread over 3 weeks
  - 6 single topic sessions over 3 or 6 weeks 
  - additional session motivating "week2" topics ?
  - exercise vs demos 
---

# THIS IS YOUR LAST CHANCE TO VOTE!! :)

### Vote for workshop format for "week 2":

A: oo
B: o
C: oooo
D:

Legend:
A: 3 Wednesdays over 3 weeks, w exercises; 17.9+24.9+1.10
B: 3 Wednesdays over 3 weeks, demo only; 17.9+24.9+1.10 ==THIS IS THE DEFAULT==
C: 6 Wednesdays (over 6 weeks), w exercises;  17.9+24.9+1.10+8.10+15.10
D: 6 Wednesdays (over 6 weeks), demo only; 17.9+24.9+1.10+8.10+15.10  

(No exercises does not stop local teams to do exercises in person and stay longer)
(We do not expect every instructors to be available for all "week 2" days)

### If exercises are back for week 2
At the end of the "lecture" parts?
Interwined like we used to do? (and less lecture time)
As separate sessions organized locally?

---
**Workshop daily timing**
  - Starting time  (no earlier than 9 iceland time (10 CEST))?
  - Lunch break?  
  - Session lengths?
  - ... 

### Vote for timings

A:
B:
C: ooooo
D: o

- A: classic 
    - 9-11 12-13:30 CEST (10-12 13-14:30 EEST) 
- B: A+1h
    - 10-12 13-14:30 CEST; (11-13 14-15:30 EEST) 
- C: A+2h (Iceland friendly) ==THIS IS THE DEFAULT==
    - 11-13 14-15:30 CEST; (12-14 15-16:30 EEST) 
- D: A+1.5h (Another icelandic friendly option)
    - 10:30-12:30 13:30-15:00 CEST; (11:30-13:30 14:30-16:00)


Format:
Timing: 


### Build Systems Course 2025

- Suggested dates for a rerun in the autumn 2025 are Tuesday 11 November - Thursday 13 November. Please indicate interest and availability in the poll on Zulip https://coderefinery.zulipchat.com/#narrow/channel/440358-events/topic/2025.20-.20Build.20System.20Hackathon/near/522448024
    - There would be overlap with AI day in Finland, but maybe it is not exactly the target audience (we are talking about 100 doctoral students + 5 RSEs who wouldn't be able to make it)
    - EG should check with Simo who might not be avail on that week, but maybe no containers this time since there is another NAISs event on the containers.
    - Last year 4 days x 3h, this year 3 days x 3h (and days are stand-alone)
    - Aalto is in for promotion with own reserchers 
    - CSC internally forwarded, SW will let JH know if there is interest
    
---

## 2025-06-02 Open discussion

Come to discuss any topic you might find interesting and please take a few notes here :) 

Autumn workshop: 
- Week 1: Sep 9,10,11 (8-11.9 internal training at NRIS, but likely not an issue)
    - ==KTH library: local room in collab with Johan, Yonglei, Ashwin; Samantha to connect library to ENCCS==
        - Best approach to separate the CR workshop communication with the "local logistics communication" is that everyone registers to main coderefinery indico, CR organisers give all swedish emails to KTH organiser. KTH organiser sends emails to their people and a form "if you are coming, register here".
        - Enrico should push to manuals "how to run a local CR workshop with watching the streaming together"
    - Oslo library is interested (local carpentry node person contacted Enrico)
    
- Week 2: 
    - setting up easier for one week, but also possible for multiple weeks
    - keep demo for second week, offer separate exercise sessions? (not us, but let local organizers do it)
KTH :check: , UiB (DP reaches out to Carpentries community), UiO (SW via Carpentries community), UI (survey to be done), UiT (GD asks around)

Project plan: link removed for archiving
- Please read if you have time, especially chapter 2.5. 

Aalto HPC kickstart course starting tomorrow.

ISC survey on HPC training will be shared later this year. Over 800 responses.

NRIS survey on training: Olivia survey indicate people are preferring documentation/self paced tutorials.


## 2025-05-26 Team meeting

- [Governance](https://github.com/coderefinery/governance-charter): Community representative in steering group meeting
    - Call for volunteers 
> Purpose and responsibilities (responsibilities may be delegated to the Community/Project Managers):

    Strategic and organizational planning
        Project approval and oversight
        Policy oversight
        Coordinate community initiatives
        Fostering collaboration among members (within and outside of CodeRefinery)
        Ensuring the effective implementation of community objectives
        Steering the lesson portfolio
        Provide a contact point
        Define and maintain the governance model
        Resolve disputes or conflicts that cannot be handled at other levels
    Overseeing contributions
        Confirms partner-level contributions.
        Confirms Community/Project Manager(s) (likely with the community's input) and delegates most daily operations to them.
        Guides the definition of the CodeRefinery community
        Guides how cross-organization events should be reported to make sure that credit goes to the right place
    Managing the brand
        Trademark management: Name, brand, and public image
        Manage intellectual property with a distributed ownership model
        Guides the definition of what event can be called “CodeRefinery workshop”
    Technical oversight
        Delegate administration of various accounts: Freshdesk, Twitter, Fosstodon, GitHub, domain name registration, HackMD, HedgeDoc, Indico, chat, mailing lists, GitLab, YouTube
        Manage the data and data sharing policies
        Manage transferring the GitLab service to another organization
    Financial oversight
        Make agreements on behalf of CodeRefinery
        Business case and budget plan
        Capacity plan
        Works with organizational partners to define in-kind contributions and roles
        Contribute to the project’s sustainability by securing sponsorships or funding


- Autumn CodeRefinery workshop
    - Trial: 
        - Week 1 (git and git collab): 9+10+11/Sep
        - Week 2 spread over 3 weeks ([poll about day in chat](https://coderefinery.zulipchat.com/#narrow/channel/316508-coderefinery-tools-workshop/topic/Autumn.202025.20CR.20workshop/near/520371709))
            - RD might be gone for one of the weeks, EG can direct
            - How to spread out over the days, incorporating exercises etc? -> discuss in chat
                - Chat suggests Wednesday might be good day
                - Timing starting could be 12 EEST - 16 EEST
                - Split exercises from lecture -> actual homework? Bring your own code?
                - Regsitration handling also needs to be thought of
                    - Likely one registration

- [Kick-off](https://hackmd.io/@coderefinery/CR4_kickoff) wrap-up 
    - Please fill in your session summaries, if you haven't yet!
    - Resulting action points:
        - SW: Finalize project plan - open for comments from team, especially 2.2 & 2.5
        - [Recurring calendar event](https://github.com/coderefinery/calendar/)
        - Set up communication channels: CodeRefinery-announcements in chat, e-mail 
        - CodeRefinery workshop definition for website
        - [Autumn workshop](https://coderefinery.zulipchat.com/#narrow/channel/316508-coderefinery-tools-workshop/topic/Autumn.202025.20CR.20workshop/with/494851182)
        - (Lessons learned from looking at statistics -> blog?)
        - Onboarding


## 2025-05-19 Ambassador meeting

Tentative planned activities for CodeRefinery Phase 4:

Activity A: Management and coordination
- A-1: Coordination of CodeRefinery workshops
- A-2: Facilitation of events
- A-3: Community building and maintenance
- A-4: Administration and reporting 
- A-5: Feedback monitoring and implementation
- A-6: Keep up to date and in contact with other initiatives/projects

Activity B: Operations
- B-1: Delivering CodeRefinery workshops
- B-2: Lesson development and maintenance
- B-3: Instructor training and development
- B-4: CodeRefinery MOOC 
- B-5: Manuals maintenance
- B-6: Website maintenance
- B-7: Lesson contribution and reusability guide

Activity C: Outreach
- C-1: Engagement of ambassador community
- C-2: Conference contributions
- C-3: Social media
- C-4: Newsletter
- C-5: Blog
- C-6: Chat digest

---

Any comments, wishes, questions?
- satellite events to other conferences?
    - SIAM CSE
    - one day ebfore/after another conference
    - have a "selling package" -> make it easy for others to talk about it too :)
        - business cards, flyers, 
        - slides:
            - https://github.com/coderefinery/presentations
            - https://github.com/coderefinery/presentations/blob/main/2024-CodeRefinery-basic.md
    - Attending as a sponsor or exhibitor could also be considered -> C2
- local meetups?

---

## 2025-05-12 Kick-off agenda

- NRIS contribution unclear at this moment
- AV equipment needed: 
    - room microphone
    - camera
    - RD will bring
- https://hackmd.io/@coderefinery/CR4_kickoff

## 2025-04-14 (low period)
- Two people there, not much CR related was discussed

## 2025-04-07 Workshop debrief

- Feedback/lessons learned of the workshop?
    - How many people watch?  This is an important question
    - Questions we would like to answer about attendance:
        - How many from each country (for reporting to local organizations) (twitch and/or youtube stats)
        - How many peolpe interact with the material later (to know how much material is used, especially week 2) (after the stream)
        - (ideally the two combined, but OK if not)
        - Registration and "attendance" by country
        - Can we see trends over time?
    - Everyone, write thoughts in "field report" issue on each lesson
    - Make other issues about major problems
    - Week 2 only demos - why?
        - Difficulty was installation
        - Perhaps set up some environment that people can run in
        - Perhaps set up local (e.g. sweden) install help/standard install instructions
        - sw installation is a big problem for us in each of the countries at the meeting (SE,NO,FI)
        - "cloud environments" one one of our clusters (which still can be used later)?
        - Even having a cloud env that is *not* usable for research after may be better than "don't have any installation or exercises anyway"
        - Keep local installation possibilities
        - Anyway rely more on local partners to make working environments (and others, say "this is only demos, we can't promise you can get an environment working, we are sorry")

- If time: What would you like to discuss during project kick-off?
    - Look at a report of stats (attendance, countries - as above)
    - New training material, new collaborations?
        - AI factories, etc - how to be relevant to them.
    - From ASC meeting: "More peolpe are coding without thinking (because of AI, but it's not much different than copy and paste)".  CR is a way to make people think some, that they realyl need.  How to deal with this.

## 2025-03-31 Workshop preparation and tech setup

## 2025-03-24 Workshop preparation

:::warning
Overlaps with install help and instructor setup test: Let's all meet at today: zoom link
:::

## 2025-03-17 Workshop preparation

- Installation instructions up-to-date? -> https://github.com/coderefinery/installation/issues/291
    - E-mail to participants was sent on last fri + reminder to be sent tomorrow
    - Not only package versions but also general clarity/usability needs to be updated -> see issues: https://github.com/coderefinery/installation/issues

- Install help session after Day 1 / Day 4 or before Day 2?
    - Separate zoom room (installhelp zoom room zoomlink ) for afterparty + support :heavy_check_mark: 
    - announce during lesson in collab notes
    - Highlight also local support, where available; 
    - Zulip #help -> one topic for workshop -> announced in intro, mention in end
- In beginning of day question on tools: Drafting:  
    - Tool setup experience for doing exercises (optional, you can also just watch)
        - Installation/setup went as described: o
        - Installation/setup was more complicated, but I solved it: o 
        - Installation/setup did not work out, I am just watching: o 
        - Did not try: o  
        - I plan on mainly watching as demos so won't be installing things: o

- Any roles missing?
    - all clear for instructors
    - Notes managers: Enrico, Diana, Radovan (day 1-3 archiving), .. 
- Any open questions? 
    - interviews before sessions? 
        - currently one person confirmed
        - RD will reach out to have someone on some days, replacement: instructors being interviewed -> let instructors know **at least day before** and maybe a day they are not teaching themselves
- Instructor tech setup session with Richard :) 

## 2025-03-10 Ambassador meeting

- Introductions
    - Name, affiliation, why are you here

- "Small tools" session?
    - linters
    - etc
    - Where to collect materials?
    - Python for SciComp has something: https://aaltoscicomp.github.io/python-for-scicomp/productivity/
    - Could be extended
- More on IDEs?
    - how to set up testing, debugger, ..?
    - replace Jupyter?
    - Which one though?
    - General intro
    - Danger of learning an IDE and not learning other things properly
        - teaching fundamentals vs teaching practical tools to use
        - matter of who is the client, knowing the audience is key
    - One way to make many happy: Tabs!
    - General its hard to find good tool to teach
    - Learning personas of the CR workshop?
        - https://coderefinery.github.io/2025-03-25-workshop/audience/ 
        - scientists, knowing basics of programming, early phases, do not know any programming tools
        - goal: get comfortable, undertsand that it is worth investing time
        - make more clearly visible in the beginning of the page!
    - Lessons on different pages and hard to get back
        - There could just be a button to bring you back to the lessons overview page
        - everything coderefinery.github.io could become the hub

- Install instructions (https://coderefinery.github.io/installation/)
    - we recommend things for long term but it can become to complex
    - comment: not obvious how easy it is to do 2nd and third after
        - x min more than previous one
        - graph with arrows?
- local teams are important; we teach general, local people teach the specifics
- new: shell crashcourse before workshop, "brain installation"
- recommendations of installation ok?
- comment: jupyter is well paired with documentation
- OpenHouse sessions
    - lesson development idea:
        - testing wrt to code generated by AI
        - how to have fun with coding (the pragmatic programmer); good practices make coding
            - hackathons
            - co-programming
            - rubber duck debugging
            - What do you have to consider
- how to distinguish our courses from others
    - we take the user perspective
    - modularity
- starting interviews? motivation, career paths, 
icebreaker
- schedule and general
    
- Open discussion
    - Any questions about the news?
    - Any feedback/ suggestions/ ... ?
    - Anything you would like to share?
    - Anything you would like feedback/ideas/ suggestions on?
    

## 2025-03-03 Team meeting

Open disucssion :) 

Instructors, please fill: https://coderefinery.zulipchat.com/#narrow/channel/215460-coderefinery/topic/Open.20House/near/502582939
-> finding a time for co-working on lesson updates and discuss other lesson related topics with your co-authors and others :) 

- Instructor updates: 
    - Dhanya and Radovan could do day 3
    - Then new co-instructor for day 2 is needed 
- Small discussion on EuroCC summit
- NAISS staffing
    - 0.5 FTE (Johan, Diana; potentially others where fit, coordinated with Joachim)
- DP: presenting something in May in Bergen, could include something on CodeRefinery
- Best practices and tools at NRIS: Two more sessions coming up :) 
- Bring your own code sessions
    - currently not planned
    - but some people willing to help
    - monthly recurring sessions would be nice
        - > discuss at phase 4 kick-off
- Phase 3 report to be approved any day (just waiting for feedback from steering group) and RB will link it from website.


## 2025-02-24 Team meeting

Open discussion :) 

We discussed:
- Workshop all good, first instructors set: https://hackmd.io/@coderefinery/Spring25_CR_planning
- Citable lessons: 
    - First step: manually
    - Then: automatize
- CodeRefinery paper:
    - general about the project (to cite the project)
    - pedagogy wise could also be interesting
        - audience? -> journal choice
        - Maybe not PLOS
        - content wise: manuals
- Data steward course:
    - How to test research IT skills? -> EG will be put something in chat
    - unknown Jargon, even if they know basics
    - trial: Tampere data steward training (EG & SW) 
        - https://hackmd.io/@AaltoSciComp/SciCompIntro 
        - > Turned into CR materials page
- Update about InfraVis: they will re-contact us for a workshop in autumn as soon as they have dates. They have contact to RB and DI.


## 2025-02-17 Team meeting

Open discussion :)

- we discussed https://hackmd.io/@coderefinery/instructor_info25
- 27 registrations for workshop; instructor/helper survey: https://link.webropolsurveys.com/S/CFA986F053D2E3FF 
- E-mail from InfraViz in Sweden as follow-up to workshop last year in Bulgaria (ELFI summer school): half day workshop wished in mid march, delayed to autumn
    - they would pay for it
    - Sundsvall in March
    - XX in Autumn
    - DI interested
- CodeRefinery submission to Nordic RSE conference
    - info presentation 
    - workshop "git masterclass"?
    - let's get RSEs excited
- https://hackmd.io/@nordic-rse/NRSE25_info



## 2025-02-10 Team meeting

- Phase 3 report draft: https://github.com/coderefinery/reports-and-proposals/tree/main/phase-3-report
  - the report is delivered to the steering group and will then be also published on our website here: https://coderefinery.org/about/reports/ 
  - Steering group meeting will be on Feb 17, agenda:
    - phase 3 report (to be approved)
    - [governance charter](https://github.com/coderefinery/governance-charter) (to be approved)
    - phase 4 (to be discussed)
- Upcoming workshop: 
    - Instructor/helper survey: https://link.webropolsurveys.com/S/CFA986F053D2E3FF
    - Co-instructor info event: Feb 19 + 24, 9-11 CET (both identical): https://hackmd.io/@coderefinery/instructor_info25 (anyone available on either date to help? -> accept the calendar invite from an hour ago)
    - Local classrooms? 
        - Espoo, Finland at CSC
        - ...
    - Workshop poster to print and distribute: https://github.com/coderefinery/posters/tree/main/2025_spring_workshop
- CR 4.0 preliminary kick-off plan : after Nordic-RSE conference in Gothenburg
    - Topics: Getting to know each other (better), plans and roles for 2025, everyone prepares, presents and summarizes one topic (like last year)
- CodeRefinery talk at HiRSE seminar series (https://www.helmholtz-hirse.de/series.html) on March 7th, 10 CET; audience: RSE germany and beyond; would someone like to join SW?
- CodeRefinery community profile: Anyone interested in coworking on this? 
   - RB: yes I am very interested in this and in learning how to do this. I might be a bit slow with helping but want to help. 
   - > https://coderefinery.zulipchat.com/#narrow/channel/215460-coderefinery/topic/Community.20statement


## 2025-02-03 Ambassador call

- Introductions
    - Name, affiliation, why are you here

Attending: Richard Darst, ab, Allesandra Vittorini Orgeas, Dhanya Pushpadas, Diana Iusan, Jakob Sauer Jørgensen, Joachim Hein, Matteo Tomasini, Paula ML, Priyanka, Pubudu Saneth Samarkoon, Sabry Razick 

### Past
- [Git masterclass open house report pt 1]( https://coderefinery.org/blog/open-house-git-masterclass/), pt 2 coming soon.
    - Interested in follow up event? Add your e-mail address below: 
        - diana.iusan@uppmax.uu.se
        - bavi@hotmail.com
        - ..
- CodeRefinery 4.0 proposal submitted
  - [Proposal](https://github.com/coderefinery/reports-and-proposals/tree/main/phase-4-proposal)
      - Continue: Large online workshops, Train the trainer, lesson dev, outreach
      - New: interest in RDM and AI connections, self-learning MOOC, CR workshop at conference
  - Potential to join for non-Nordics organizations at any time, see [Info for new organizations](https://github.com/coderefinery/reports-and-proposals/blob/main/phase-4-proposal/info_for_new_organizations.md)
- Some +- new derivative material sets by RB:
    - [Reproducible Python for Machine Learning](https://coderefinery.github.io/reproducible-python-ml/)
    - [Data visualization with Python](https://coderefinery.github.io/data-visualization-python/)
    - ["CodeRefinery in an hour"](https://coderefinery.github.io/research-software-engineering/)

### Upcoming
- [Spring workshop](https://coderefinery.github.io/2025-03-25-workshop/): March 25-27 and April 1-3, 2025
    - Role distributions in progress: co-instructor, notes helper, team lead, local host, communications support, let us know if you wanna help :) 
    - Co-instructor info event: Feb 19 + 24, 9-11 CET (both identical)
- [Nordic-RSE Conference](https://nordic-rse.org/nrse2025/), May 20+21 in Gothenburg, Sweden
- Autumn workshop dates: September 16.-18. and 23.-25. 2025
- [Code & Collaborate: The FAIRytale of Software Development](https://www.cecam.org/workshop-details/code-collaborate-the-fairytale-of-software-development-1447)
    - CR material used

- AI-assisted coding materials from NL:
    - https://www.esciencecenter.nl/event/ai-assisted-coding-with-codeium/
        - https://github.com/carpentries-incubator/gen-ai-coding
    - https://hackmd.io/@carlosug/BkN8lz8EA
- Wish: CR workshop poster to print (one general for the workshop and one adaptable if local room is available)
    - WIP: https://github.com/coderefinery/posters/pull/6

### Onboarding assitance 
 - From UiO Pubudu will transfer his Machine learning course from NRIS to CR, to attackt more contribution support. He needs some guidnace on how to get started 


## 2025-01-27 Team meeting

Attending: RD, TP, SW

(we only discussed the instructor info event)

- :cake: CR 4.0 Proposal submitted to NeiC
    - New partner: Iceland
    - Some other partners in new constellation
- Spring CR workshop planning status:
    - Planning page: https://hackmd.io/@coderefinery/Spring25_CR_planning
    - Webpage: 
    - Registration: 
    - Instructors - survey being prepared by SW
    - Instructor info event date: Feb 19/24 (we'll do both)
        - (30min) About CR and stuff, how to join this workshop, why, etc.
        - (15min) Lesson revision and preparation (revision checklists, common problems to look for, etc)
            - amount of changes necessary
        - (15min) How to prepare with your co-instructor
            - who does what, roles
            - runthrough
        - (60min, RD) Livestream practicalities (real practice of what it's like during the stream, try it out in small groups)
            - as instructor
            - as local organizer
- PR: link check implementation for website and lessons: https://github.com/coderefinery/coderefinery.org/pull/918
- CR Teaser video: https://github.com/coderefinery/coderefinery.org/issues/849
- "git masterclass" Open House
    - first report blogpost ready for review: https://github.com/coderefinery/coderefinery.org/pull/921
    - content blog post in progress: https://hackmd.io/@coderefinery/adv_git_blog
        - help needed
- How to make it more attractive for partners to fund travels "for CodeRefinery"?
    - Let's collect some strategies/reasoning or other ways to fund travels
        - Combine with other work related travel
        - Prepare a contribution (collaboration with other places seems to look good); team happy to help; lots of materials available
        - Some conferences offer travel grants
            - CR contribution seems to be seen as good thing
            - Check: 
                - Society of RSE in UK
                - Jülich Supercomputing Center/HiRSE for deRSE
                - Software Sustainability Institute
                - Conference own travel grant scheme
                - ...
        - CR also has travel funds (TBD)
        - ...


- CodeRefinery talk at HiRSE seminar series (https://www.helmholtz-hirse.de/series.html) on March 7th; audience: RSE germany and beyond; would someone like to join SW?

- 

## 2025-01-20 Team meeting

Attending: EG, DI, RD, RB, JH, TP, SW, BL


- Proposal for phase 4 (deadline Jan 23)
    - BL, Aalto, CSC support the AI workshop ideas
    - NAISS: different discussions in progress, some people in NAISS very happy with CR and want to continue
    - UiO: plan to hire one person to work on CR ~ full time; thanks to SR
    - NTNU: thanks to BL to get it listed separately
    - Travel money: 
        - Could also be asked from European things
        - Let's ask for what we need to do meaningful week
        - Split team meeting and conference (outreach)
        - Team meetings around conferences?
        - NeiC AHM: we often met there, if not available then we definitely NEED the yearly team meeting. 
    - And for the internal meetings we can also try to brand them so that it applies to our normal jobs, "nordic teaching collaboraiton workshou" instead of "CR team meeting".  This also helps to draw in others
    - NeiC situation: Parent is not anymore Nordforsk, but CSC, Tomasz is director and project owner; funds are managed by CSC, 

- Any questions about NRIS workflows/Snakemake course tomorrow? (potentially moved to CR)
- Collaborative courses last year: Continue?
    - continue collaborations where needed
    - reuse materials
- Website and Lessons analytics
    - We use plausible analytics for non personal data tracking
    - website and lessons
    - Should we continue?
        - not google
        - if no ethical concerns
        - everything that does not require consent
        - lets also use the data in reporting and other
        - unique is an estimate (reset every 6 hours or so)
        - explain in privacy policy
        - how accurate is the tracking? How can it be blocking
    - Course pages: Nordic
    - Integration with CSC Matomo would be good to have it managed somewhere else

- Reserve dates for autumn CR team meeting?
    - Poll for dates and location 
    - Helsinki proposed, but open for others to start 

- RI service staff meeting in Nordics

- NTNU: plan to do C++ course online in Sep?
    - Looking for collaborators; contact BL if interested
    - Email to Alan Simpson, EPCC,
    - Hi Alan,
as I mentioned, I am planning a online C++ for hpc course in the autumn. It will be more or less a copy of Andrew Lumsdaines course, https://lums658.github.io/amath583s19/.
He did this course at the University of Washington in 2017-2019. The lessons are licenced under CC BY-NC-SA 4.0. I will use the same licence, but of course credit him as the original author. Beyond basic C++ and the C++ standard template library, Lumsdaine cover also the NVIDIA Thrust library, https://developer.nvidia.com/thrust as a mean to program GPUs and he also touches upon MPI. I am thinking of replacing NVidia Thrust and MPI with lessons on Kokkos, https://github.com/kokkos. Raja, https://github.com/llnl/raja might be an alternative, but currently I don't know
the difference between Kokkos and Raja, and Kokkos seems more well documented.
 
I have asked around in my own organization here at NTNU and in the national HPC-organization, Norwegian Research Infrastructue Services (NRIS), http://www.nris.no, whether someone will do the course with me, but I have not got any positive answers yet. I would be super cool if someone from EPCC would like to join me in this project. Propably we could get some European funding, as there is a range of EU training initiatives in
supercomputing/HPC.
 
What needs to be done is to create example code/tutorials based on the lessons from Lumsdaines course. The lessons probably need to be reframed,
but they can be more less used as they are. I have sofar gone through approximately half of the lessons. Currently I am thinking of using the
CodeRefinery,https://coderefinery.org , teaching setup, where the lessons are given on Zoom but streamed to Twitch. The lessons are recorded and published on YouTube afterwards. CodeRefinery use a shared document to commmunicate with the participants, instead of the Zoom chat. In this
way the questions and answers are documented and available for everyone afterwards. The shared document is also used to share links to the lessons and other resources.
 
I add also a link to a talk Andrew Lumsdaine gave about modern C++ as way to program supercomputers,
Modern C++ for High-Performanc Computing, https://www.youtube.com/watch?v=05JD2RQdwpo
Modern C++ for High-Performance Computing - slides: https://www.exascaleproject.org/event/cpp4HPC/
 
Look forward to hear from you.
 
Yours sincerely,
Bjørn Lindi
HPC-gruppa, NTNU
Mobile: +47 918 418 71
    - 


---

## 2025-01-14 OpenHouse

-> https://hackmd.io/@coderefinery/oh_git_masterclass

## 2025-01-13 Team meeting

Attending: RD, DI, JH, RB, EG, BL

- CodeRefinery news and info
    - CodeRefinery continuation
        - Phase 3 until end of Feb'25
        - Phase 4 application to NeiC in preparation
            - NeiC now hosted by CSC, Tomasz M appointed interim director
            - NeiC funding in future only travel funding
                - change: coordination will need to be in-kind too    
            - Risk: New partner worries about in-kind coordination and contribution
            - Deadline Jan 23 
            - WIP: https://github.com/coderefinery/reports-and-proposals/tree/main/phase-4-proposal
            - RB will draft a starting point for 5-ish page proposal by tomorrow
                - NAISS meeting end of week: draft would be nice
                - general info: we continue what we do, onboard new organizations, weave in AI (because some of in-kind funding will come from AI projects)
                - plan: collaboration will apply for EU funding
            - Info for interested organizations (WIP): https://github.com/coderefinery/reports-and-proposals/blob/main/phase-4-proposal/info_for_new_organizations.md
            - Letters of commitment needed from your home organization until early Feb (but ASAP):
                - template: https://github.com/coderefinery/reports-and-proposals/blob/main/phase-4-proposal/letter_of_commitment_template.md 
                - Aalto,FI: in progress
                - CSC, FI: SW on it
                - NRIS, NO: RB will do it 
                   - UiB included via NRIS 
                - UiO, NO: RB will send to JKN with SR in copy
                - NTNU, NO: BL will forward letter
                - NAISS, SE: in progress
                - DK: RB will do it
                - Iceland/Baltics: SW outreach to NeiC representatives in progress with TM
    - OpenHouse
        - Last open house in Dec: https://hackmd.io/@coderefinery/workshop_format_ideas
        - Next open house tomorrow 9-12 CET: https://hackmd.io/@coderefinery/oh_git_masterclass
    - Spring CR
        - Date: March 25-27 and April 1-3, 2025
        - Coordinators: Enrico and Diana
        - Website: https://coderefinery.github.io/2025-03-25-workshop/ (draft)
        - Team interest: 
            - teaching: RB, RD, BL, DP
            - helping: DP
            - outreach: DP
            - no can do: 
        - Practical TTT ("Make the livestream stuff comfortable for everyone")
            - Coordinator: ...
            - Instructors: RD, BL, RB ...
            - Participants: ...
            - time req: 1h group discussion + 1h in groups of 2-3.
    - Introduction topic in chat, encourage your colleagues to introduce themselves :) 
    - Events and outreach
        - RB multiple in-person teaching events:
           - Python workshop for computational chemists: https://coderefinery.github.io/python-progression/
           - NRIS event about Snakemake, Jan 21: https://documentation.sigma2.no/training/events/2025-spring-best-practices-tools.html#episode-1-21-01-2025-10-00-12-00-cet-how-to-parallelize-independent-tasks-on-hpc
           - One-week in-person CodeRefinery workshop in Tromso, tailored towards ML end of Jan 
        - RB, RD, SW: Code4Thought recording this week
        - DP, SW: poster submission to ISC in progress
        - SW co-submitted minisymposium to PASC incl CodeRefinery talk
        - SW co-submitted tutorial to ISC "best practices in HPC training", based on CR TTT
        - Potential for CR short talk at EuroCC BoF at ISC
        - [BioNT course using CR material](https://www.cecam.org/workshop-details/code-collaborate-the-fairytale-of-software-development-1447)
        - Starting a machine learning training and need to think how this could be part of CR as well (e.g. https://naic.pages.sigma2.no/tutorials/bioinformatics/python4bioinformatics/)
            - re-delivery possible as CodeRefinery after the first event
            - RD can help with streaming part, BL can help with the shared document 
    - AOB
- Open discussion

## 2024-12-17 OpenHouse

-> https://hackmd.io/@coderefinery/workshop_format_ideas

## 2024-12-16 Ambassador call (1 hour)

- Introductions
- CodeRefinery news and info
    - [8 years of CodeRefinery - celebratory blog post](https://coderefinery.org/blog/2024/09/19/celebrating-8-years/)
    - [Governance](https://github.com/coderefinery/governance-charter)
        - living document
        - version 1 to go live in February
        - goal: make it easier/clearer to join/contribute
        - comments welcome (on GitHub or Google Doc or email or chat)
    - Outreach
        - Carpentries Connect with a poster 
            - ![image](https://hackmd.io/_uploads/H1bjjKp41e.png)
            - Great discussions, experience sharing, instructor exchange
                - Advanced Git curriculum development hackathon
                - Designing Effective Intermediate-Level Courses: Challenges and Insights
            - Some blogposts coming soon 
        - Code4Science symposium by deRSE (Summary will soon be published in German, SW to work on dissemination to Nordics)
            - Research software competencies discussions to develop recommendations for action
                - Multiplicators, talk about it 
                - Teach from beginner to advanced level , show tools, material collaboration and reuse
                - get leaders aboard
                - integration into curricula
                - provide infrastructure
                - include funders in discussuion
                - low barrier onboarding
                - success and horror stories
                - policies
        - Plans for for further outreach: 
            - ISC deadline coming: events channel to coordinate (https://coderefinery.zulipchat.com/#narrow/channel/440358-events)
    - Upcoming
        - Timing for next workshop :calendar: -> Go vote: https://coderefinery.zulipchat.com/#narrow/channel/316508-coderefinery-tools-workshop/topic/Spring.202025.20CR.20workshop/near/478247758
        - Open House events (next tomorrow tue 9-12 CET, same Zoom link as this meeting, topic 2nd week of CodeRefinery) :wave:  -> Collaborative notes: https://hackmd.io/@coderefinery/workshop_format_ideas (you can also add ideas if you cannot join tomorrow)
        - Advent of code meetup (2024-12-19 9-11 CET, same Zoom link as this meeting), discuss, share and learn :heart: 
           - https://adventofcode.com/
           - we will try to solve 1-2 programming puzzles together 
- Open discussion
    - Practical tech train the trainer before the next workshop? -> will be organized
    - KiT: wants to join biyearly workshop "with own classroom"
        - CR TTT is somewhat similar to Carpentries
        - Good to get to test technical aspects before teaching in the workshop
        - MM interested to help more :) 
        - Instructor meetup in ~Jan/February
    - Changes to lesson materials
        - Small changes: go ahead send a Pull Request to a lesson
        - Larger changes: Open discussion in chat or in issue in the lesson repository
        - Some changes may fit as optional exercises, or additional material/episodes
        - Use intructor guide to build the learning path through the modules
        - Also removal of certain parts can be suggested
 

## 2024-12-09 Open discussion

## 2024-12-02 Open discussion

## 2024-11-25 Reports and news

- SC '24
    - Spack going big
    - MultiGPU
    - nice keynotes on HPC success stories and weather forecast (comination of ML and traditional methods)
    - Carpentries mentioned in a session on modern Fortran
        - amount and visibility of teaching of modern fortran needs to be improved
        - https://carpentries-incubator.github.io/intro-to-modern-fortran/
    - Emulation of floating point arithmetics with 32 or 64 precision on lower-bit hardware in modern GPUs is an active field of development. Good speed and performance/Watt demonstrated.
- Python for SciComp
    - first time 3 days
    - all in all alL went well :) 
- RSSE series (Radovan) - Enabling Reproducibility through Research Code
    - Recording: https://rsse.africa/events-rsse-africa/2024-11-14/
- CarpentryConnect
    - Good community connections
    - Multiple interested in teaching / Ambassador / more info, SW to send e-mails end of this week
    - OLS / DRA / Carpentries happy to help with whatever needed
- BioNT
    - focus on industry and job seekers
    - RD gave training
    - resuing materials
    - mention CR 
- Governance
    - What if someone wanted to join CR?
- OpenHouse events coming up
    - https://coderefinery.org/join/meetings/#open-house-events
- RD: Manuals vs train-the-trainer organization, adding practical practice
    - exercises to TTT materials
    - why and lots background info into manuals 
    - manuals need some updates

## 2024-11-18 Team call
- Discussing train the trainer before next CR tools Spring 2025
- Platforms for MOOC (moodle, vs coursera, vs udemy)


## 2024-11-11 Governance

- We will discuss: https://github.com/coderefinery/governance-charter
- This is about creating a framework for making big-picture decisions about the project and its intellectual property
  - Could you highlight a bit what exactly is different in this governance draft to how it is done now?
    - situation now:
      - governance model is the PPS model (it is a project steering model developed by Tieto-Evry) which defines how projects can be steered and managed with clear roles for project owner (NeIC, TM), project manager, steering group
      - big-picture decisions: steering group
      - day-to-day management: project manager
      - intellectual property management: undefined
      - trademark management: basically undefined
      - "it works" but ...
    - why RB believes we need something different in future:
      - PPS model is good but might not be enough anymore
      - PPS model is more administration-facing but we need something community-facing
      - what if NeIC stops funding it? (it looks like NeIC might continue funding but this was a clear risk)
      - what if NeIC stops to exist? (also this won't happen soon but this was a clear risk)
      - I belive that more than one person should make decisions about this project
      - what if there is disagreement? (not a problem yet)
      - what if somebody has questions about intellectual property and name and logo and labels?
      - clarifying and democtracizing the decision process might make it more inviting for people and organizations to contribute their time and in-kind
  - There is a sentence "We will continue giving courses like we have been doing": This would be interesting to look in deeper. Not necessarily to write it differently in the governance document, but so that all contributors and partners are on same page. We have 2 large tools workshops, and a train the trainer workshop, where the CodeRefinery label is quite clear. We make it happen. But then there is other courses, some of which have a lot of "CR contributions" , others only few. Some are partly advertized as CodeRefinery workshops others mention it in contributions. It would be interesting to look into this more. Whats our training portfolio? Who can put the CR logo on their training etc. Maybe this needs a separate discussion. Just wanted to bring it up now to not forget.
    - our training portfolio: it evolved and it's basically the lessons page but it's organic and needs to be more clearly defined and steered and the document is an attempt to make this easier or even possible
    - who can put the CR logo on their training: same as above. this wasn't clearly defined and it wasn't a big problem yet since we were small but now we are at a size/growth where this needs some structure.
    - RD: I would interpert this as "This document isn't proposing to change anything right now" but it's up to the new advisory board and community to figure out the place for the smaller community workshops.

- Please ask yourself and answer here or in the GitHub repo or in the Google Doc (linked from GitHub repo):
  - Would you be happy to contribute to a project that would be organized and governed that way?
  - Even if you stopped contributing today, would you be comfortable if the outlined organization structure would make decisions about your past contributions? (data, lessons, intellectual property, trademark)
  - What is missing in that document?
  - What would you like to see changed or reformulated?
- Next steps:
  - RB will request comments from NeIC and the steering group
  - Goal is to get this approved before March 1st, 2025

What to modify:
  - [SR] There is no indication on who will look for money ? doean CR need money ? 
     - connection to finances and funding needs to be clarirfied
     - [SR] The governance structure would also depends on how it is funded. 
  - shorten the mission/vision/guiding principles to fewer bullet points (but please help commenting there so that it becomes "our" mission/vision and not one person's)
  - add historical background context to the document to make it clearer why this is needed and what was there before
  - cross-border events might need clearer guidelines about advertising and reporting (can I report a large collaborative workshop as "our" work if "our" contribution was 10% ?)
  - clarify what CodeRefinery workshop means

## 2024-11-04 Ambassador call

- Welcome
- Introductions
- Ambassador stories to share
  - reusing CR git material to make my own course (with mixed results - bad parts due to my mistakes)
- CodeRefinery news
    - September workshop
        - [Stats](https://coderefinery.org/about/statistics/) 
        - Bring your own code sessions: see below
    - [CodeRefinery train the trainer workshop](https://coderefinery.org/blog/train-the-trainer/)
    - [Python for Scientific Computing (starting tomorrow)](https://scicomp.aalto.fi/training/scip/python-for-scicomp-2024/)
    - [Goodies](https://coderefinery.org/about/goodies/)
    - [Slideset]() (ambassador wish), [source](https://github.com/coderefinery/presentations)
    - CR at [CarpentryConnect](https://biont-training.eu/CarpentryConnect2024.html) (next week)
    - Working on the future of the project :sunny: 
- Reminder: Newsletter and digest
    - Newsletter: Once in a while: https://postit.csc.fi/sympa/subscribe/coderefinery
    - Chat digest, weekly: https://postit.csc.fi/sympa/subscribe/coderefinery-team
- Would you like to be on the website? (let us know in chat!)
- What do you need from us? 
- Open discussion
    - Discussions around Certification and Examination, testing knowledge retention
    - Bring your own code experiences from different places with support sessions
    - Workshops: twice a year "main CodeRefinery" + many others 
    - Experiences with "background knowledge" needed for advanced computing courses, ie people work with computers but do not know how a filesystem is built up, or how a computer in general works (important to get some of the HPC concepts etc)
        - RD/Aalto figures here:
            - https://github.com/AaltoSciComp/aaltoscicomp-graphics/blob/master/figures/learning-slopes.png
            - https://github.com/AaltoSciComp/aaltoscicomp-graphics/blob/master/figures/learning-slopes-extra.png

Summary: 

On Monday, we held our third Ambassador Call, bringing together our ambassador community for another engaging session. After a brief round of introductions, we shared the latest updates and outcomes from previous calls (see [notes](https://hackmd.io/@coderefinery/team-meeting)).

The following discussion covered a variety of topics, including insights from different organizations on hosting "Bring Your Own Code" or other support sessions, methods for recognizing attendance at CodeRefinery and other workshops ("Do we need an exam?"). We also discussed the prerequisites for computing courses, debating whether introductory "How Computers Work" sessions or basic filesystem knowledge should be required.

If this sounds intriguing, we’d love to have you join the CodeRefinery Ambassador Program! [Sign up](https://postit.csc.fi/sympa/subscribe/coderefinery-ambassadors/) to stay connected. As an ambassador, your role can be as unique as you are — whether it’s sharing information with your network, hosting your own classroom for a CodeRefinery workshop, co-developing lesson materials, or even teaching alongside us. The only requirement? A passion for CodeRefinery and the topics we cover.



## 2024-10-28 Catch up and reports from recent and upcoming events

- CodeRefinery Bring your own code session 1 (Radovan and Diana)
    - FUN :) 
    - 5-6 people, screens were shared, ton of questions (container, structure Python code, when to move out of one to multiple files)
    - good feedback
- CodeRefinery Bring your own code session 2: moved to Dec 18
    - 10-12 CET/ 11-13 EET 
- Python for Scientific Computing: status and help needed
    - Install instructions need help (moving away from Anaconda)
    - Testing and update needs to be done, especially Windows
        - Installing and activating a environment from file documentation is needed
    - This does not have an issue, discussion on chat
    - RD takes and tries to do the first update by tomorrow afternoon.
    - Parallel programming: co-instructor needed: RD
        - mpi4py? - yes
        - RD and JH to have a chat :) 
- HPC training ecosystem session at EuroCC2 "Best practices in HPC training" training
    - Some notes in chat: https://coderefinery.zulipchat.com/#narrow/channel/440358-events/topic/2024.20-.20Best.20practices.20in.20HPC.20training
    - Nice to see what others are doing
    - Too little time for interaction, collaboration 
    - Repeat once in a while with more interaction
    - Morning session (not too late in afternoon)
    - What should we do in reaction to it?
        - more documentation to the CR lesson template
- Nordic-RSE:**Advent of Code** session
   - Dec 19. Please let RB know if you want a cal invite or in chat (#nordic-rse channel) 
   - Goal to meet for half a day, work together, have fun
   - Previous years puzzles are also available
   - https://adventofcode.com/
- Spring CodeRefinery dates in March/April 2025
  - dates to avoid?
  - preferred dates?
  - -> https://coderefinery.zulipchat.com/#narrow/channel/316508-coderefinery-tools-workshop/topic/Spring.202025.20CR.20workshop
- NeiC wants CR to continue, even without proposal :tada:
    - What it means for your organization: TBD
    - NeiC encourages to ask for EU funding
        - "AI call (soon, CSC & Aalto involved)""
        - "training staff in these practices"
- Celebratory blog-post: Reviewers wanted!
    - [PR](https://github.com/coderefinery/coderefinery.org/blob/b4e869c23eeae669204a84ca9258570e51ba21f9/content/blog/2024-09-19-celebration.md)
- Updates to [Meetings tab on website](https://coderefinery.org/join/meetings/)
    - New minutes archive repo
- AOB?
    - Ambassador call next week :) 


## 2024-10-21

- Python for scientific computing Nov 5-7
- Bring your own code session Oct 22 and 29
- To be discussed later at co-work: ideas on how to better manage and follow-up on support@coderefinery.org (follow-up not meaning answering but how to close issues)
- GitLab service future: looking good but documents still to be written and signed but it looks like DK might be able to continue running this in-kind
## 2024-09-30

- Let's collect topics for topical meetings rest of this year
    - the role of AI: tools, ethics (what can be good to use, what to avoid)
    - GPU computing
    - discussing/exploring which cloud instances we could use/recommend to run workshops when local installation fails or is not possible/desired 
- Co-work session later today: RB has steering group meeting at the same time
- Oct 22 bring-your-code session
- Oct 22 (at same time as BYOC): request from ENCCS for one person to present CodeRefinery for 5-10 mins and then join a discussion as part of "HPC training ecosystem discussion in Europe" (contact/co-organizer: Thor)
   - Oct 22, 14:00 - 16:00 
   - JH is interested
- We have now a short slidedeck (thanks to SW!): https://coderefinery.org/about/presentations/
- We should start scheduling 2025 workshops.



## 2024-09-23

- publishing participation data
   - registration data
   - live participation data
   - both needs to go on the website 
- writing down lessons learned
   - we need to remove workload from one person for streaming/recording/postprocessing 
   - summarize lessons learned in a blog post
   - starting from chat (there is a thread on it)
   - how people can help: write down one or two bullet points in the chat 
- bring your own code sessions
- until when to keep exercise repositories up
    - DI: I specified November 1st in the email to participants
- workshop website template: backporting changes
- chat digest: RB will send soon, was too busy

```quote
Team meeting summary 2024-09-23

We are post-processing the recent online workshop. Next steps
will be to write a short blog post on lessons learned and to document all improvements into manuals, issues, and templates, so that we have this knowledge available next time we run such an event.

Today we also discussed that the more senior instructors can in future focus more on mentoring new instructors. Train-the-trainer workshop could happen "in passing" while we onboard and mentor.
```



## 2024-09-16

- pre-check for the streaming tomorrow
    - Enrico will be streaming from CS dept
- Bjorn and Hossein for thursday automatted testing
- All ready for this week
- Build course, those interested we meet on Monday 


## 2024-09-09 CodeRefinery workshop planning

- open to-dos and roles for the workshop starting tomorrow? Add names
    - Planning doc: https://hackmd.io/@coderefinery/2024-sep-ws-planning
    - Communication with participants: practical info sent just before 11:00 CEST; not sure if someone registered after
        - all info also in registration confirmation e-mail
    - Notes manager/preparer/archiver: 
        - Samantha week 1
        - Radovan week 2 - Thu (but cannot Tue or Wed)
        - Björn week 2
    - Support for answering questions in notes: 
        - Aalto people
        - Aurelie? -> SW asks
    - SW to ask in chat about subtitle fixing of recording
    - Daily outro: 
        - RD + instructors
    - Day 6 outro: 
        - RD
    - Documentation: Ashwin & Jarno :heavy_check_mark: 
    - Jupyter: Diana & Jarno :heavy_check_mark: 
    - Day 3:
        - collaborative exercise: stream pauses during exercise sessions
        - instructor guide includes some hints
    - Communications from last workshop?
        - emails sent after every day?
            - at least one email before day 3
- AOB
    - UiT zoom will stop working Oct 1. Anybody can create a semi-eternal room and update this page here?
       - how I created the room previously: recurrent event but no specific time so it worked any time of the day and year
       - CSC will host
            - allow anyone to share screen
            - no waiting time
        - SW will update link in this doc :heavy_check_mark: 
    - Build systems course 
        - 50 registration
            - 14 Finland
        - one group for hackathon
        - support session FI: 0 registrations
        - 23.10 open for anyone to join
            - Dhanya will emphasize for norwegian participants
        - social media outreach to be done


## 2024-09-02 CodeRefinery workshop planning

- fill remaining instructor slots for September workshop and confirm that current instructors names are fine so we can publish them on workshop website
- installation instruction updates
- lesson issues
- communication planning
    - emails and social media
    - let SW know what help is needed
    - https://github.com/coderefinery/2024-09-10-workshop/pull/13
- RD is ready to do tech management as normal, and teach day 1 (and other days)
    - In general rushing to prepare for tomorrow.

## 2024-08-26 CodeRefinery workshop planning

- upcoming workshops
    - planning doc for tools workshop: https://hackmd.io/@coderefinery/2024-sep-ws-planning
    - train the trainer
        - computational thinking slides coming later today
        - teaching philosophies all ok
        - co-teaching all ok
        - teaching gems: suggest your topic here: https://github.com/coderefinery/train-the-trainer/issues/90
        - session 4:
            - help wanted: Björn
            - chat on wednesday
            - co-teachers
- new trainers?
- CR calendar
    - RB will add onboarding and install sessions + check schedule
- advertisements
  - BYOClassroom advertisements: https://coderefinery.org/blog/bring-your-own-classroom/
  - Social media intro to lessons? 
  - Newsletter & ambassadors
      - draft: co-working
- onboarding (who needs, communication lead?)
    - SW ask from Enrico in chat
- Quality assurance, trainers
    - feedback
    - co-teaching
    - questions
    - collaborative teaching materials
    - assessment: no final exam, no direct contact personal checks, 
        - CR: "take what you need" and share forward
        - Could have more directed polls? 
        - no capacity/connection to do the assessment -> up to local organizers
- installation instructions
    - all instructors: please check "your sessions" on installation instructions, all up to date? all versions correct? please also look into issues for "your" lesson repositories.

social media summary (RB will post):
```
Team meeting summary 2024-08-26

This was a coordination meeting preparing for the train-the-trainer sessions 3 (tomorrow) and 4 (next week), and our tools workshop starting in two weeks.

It's still possible to register and still possible to join as volunteer/helper/co-instructor.
```




## 2024-08-19 CodeRefinery Workshop planning

- Upcoming workshops
- Current state of tools workshop planning
- Burning open issues ; update Mon evening: all done :heavy_check_mark: 
    - Publish BYOC blog: https://github.com/coderefinery/coderefinery.org/pull/887 
    - BYOC advertizement drafting: https://hackmd.io/@coderefinery/BYOC_blog


## 2024-08-12 CodeRefinery ambassadors

- Introduction round
    - Name
    - My community
    - Optional: What connects you to CodeRefinery?
    - Optional: Would you like to be more involved in the project?
- Check in: How is your day going? [Emoji list](https://github.com/ikatyang/emoji-cheat-sheet)
    - SW: :tornado: :question: 
    - RB: :man-running: :clock1: :slightly_smiling_face: 
    - RD: :pencil: 
    - MvV: :man-running: :musical_keyboard:
    - YW: :train: :pencil2:
    - AA:
         - Nordic Neuromorphs | NorN with its Journal Club is a community initiative by ENCCS and KTH Neuromorphic group.
Join us on the Nordic Neuromorphs | NorN Discord server, either via the app or in your browser: [link](https://discord.com/invite/ufJv8WsSpx) 
Would you like to present something from your research during the next JC – contact anastasiia.andriievska@ri.se
[NorN group within EuroCC on EBRAINS subcommunity](https://community.ebrains.eu/_communities/-NemfZoebXqhRakOzyx3/feed/-NfpbRb_OLNtBiFrZPtJ)
         - [EuroCC Subcommunity on EBRAINS](https://community.ebrains.eu/_communities/-NVYhvggnIIaNJyiWXSe/about)
         - [SQS](https://swedishquantumsociety.vercel.app/https://swedishquantumsociety.vercel.app/)
    - DP :file_folder: :books: 
    - MT :headphones: :desktop_computer:  (nordic-RSE: https://nordic-rse.org/about/membership/)
 
- Short intro: What's the CodeRefinery ambassador program?
    - https://coderefinery.github.io/manuals/ambassadors/
    - https://coderefinery.org/join/individuals/#coderefinery-ambassador

- What we can offer:
    - A chance to influence the future of the project 
    - Visibility in social media and/or on our webpage
    - [Ambassador newsletter](https://postit.csc.fi/sympa/subscribe/coderefinery-ambassadors/)
    - Support for organizing local events or other activities

- Collecting needs and wishes of ambassadors, Open Q&A, Feedback, Suggestions
    - Funding: 
        - Pairing up with doctoral programs?
        - ERASMUS (staff exchange)
            - https://erasmus-plus.ec.europa.eu/opportunities/opportunities-for-individuals/staff-training/higher-education-staff-training
            - RD: It seems like it mostly funds travel cost.  I would be happy to receve people at Aalto and help them teach with us, but there is no significant in-person interaction to come to.
        - European Open Science Cloud
    - Co-teaching as knowledge exchange program
    - Group learning about documentation?
        - Documentation lesson: https://coderefinery.github.io/documentation/
        - Mini workshop with a documentation segment: https://coderefinery.github.io/mini-workshop/2/documentation/
    - Share workshop poster

- Events
    - [Next online CR workshop](https://coderefinery.github.io/2024-09-10-workshop/): 10.-12.9 + 17.-19.9.24
        - Co-instructors and bring your own classroom
    - [Gothenburg CR workshop](https://coderefinery.github.io/2024-08-27-gothenburg/): Aug. 27-29
    - [Train-the-trainer](https://coderefinery.github.io/train-the-trainer/): Four Tuesdays August 10 - September 3
    - [Build systems training](https://www.kth.se/form/build-systems-course-and-hackathon-part-i): Oct
    - CodeRefinery meetings every Mon 14 CEST
    - Co-working sessions every Mon 15 CEST

- Want stickers/iron-on sheets? Write your e-mail address and we'll contact you:
    - Matteo matteo.tomasini@lir.gu.se (stickers!)
    - Björn bjorn.claremar@uppmax.uu.se
    - Thor Wikfeldt <thor.wikfeldt@ri.se> and cc: "Anastasiia Andriievska" <anastasiia.andriievska@ri.se> and "Yonglei Wang" <yonglei@nsc.liu.se> – I think we would like all the options, but please email us further.
  Note from Thor: I would like to buy a CR t-shirt, but the project can't absorb money :sweat_smile:
      - We have iron-on sheets with the logo in different  to make your own T-shirt :) 
    - ...

-> We will send out stickers etc during September :)

- Ambassadors to website
    - Raphaela Heil (Uppsala, Sweden), raphaela.m.heil@gmail.com (without affiliation for now)
    - Ding He, dinghe@biosustain.dtu.dk (Technical Univeristy of Denmark, Denmark)
    - Yonglei Wang, yonglei@nsc.liu.se

Contact CodeRefinery: Zulip chat (https://coderefinery.zulipchat.com/) or support@coderefinery.org 

Social media summary:

```
Today we met with the CodeRefinery ambassadors, got some feedback on what could be possible funding sources for the future and what would be needed for more effective ambassador work. 
Thank you! - We will take them into account and share results with you in the future. 
If YOU are missing some information about the project or our workshops, please let us know in comments :) 
``` 

## 2024-08-05 CodeRefinery workshops

Check in: How is your day going? 
Emoji list: https://github.com/ikatyang/emoji-cheat-sheet
- Samantha: :tornado: 
- Johan :sunny: 
- Radovan :mountain: of :hammer_and_wrench:
- Richard: :runner: (busy with stuff after vacations are done)
- Bjørn :-)
- Sabry 
- Raul: :hot_face: quite warm today in NL
- Diana: :woman_scientist: catching up with work after vacation

Agenda and notes:
- Intro for new people :sunflower: 
- Upcoming workshops summary
    - Train the trainer
        - Preparations in progress: https://github.com/coderefinery/train-the-trainer/issues
        - RD: my only hard prep is the streaming stuff.  Not hard to do but someone could take a look once it's done and see if it's reproducible.
    - Short workshop at PDC summer school (in-person, Stockholm)
    - September online workshop
        - Planning: https://hackmd.io/@coderefinery/2024-sep-ws-planning
        - RD: what can be splitted out to others: install instructions check, 
    - Gothenburg
        - Planning: https://hackmd.io/@coderefinery/2024-aug-gbg-ws-planning
    - Build systems course and hackathon
        - Planning: https://kth-my.sharepoint.com/:w:/g/personal/hellsvik_ug_kth_se/EdyGmC4VmkxPvx5-9Aedv0sBqU14yoakbR5VI6t5sLUtAQ
        - Open up online support session on 23.10 for "all"
            - Let SW know if you want to join as expert :) 
               - RB can join

- Possible application to NeIC for a phase 4
   - We can present a proposal to NeIC either during a NeIC workshop mid September (proposal draft would have to be ready by Sep 5 or 6), or for a possible open call around December. Everything very tentative. But if we (and our organizations) want to apply for this, we can start drafting.

- Open questions, discussions, open tasks

Social media summary:

``` 
Team meeting summary 2024-08-05

It's the first meeting after a summer break and we updated
all of us about upcoming workshops and events and there are
many: https://coderefinery.org/#news

Our train-the-trainer workshop series already starts next week!

Lots to do still but also lots to look forward to.
```

## 2024-06-17 CodeRefinery get-together

### Everybody shares one work-related "win of the year" from their 2024 so far?

What does "win of the year" mean?
- some good moment from your work
- some success story, small or large
- does not have to be CodeRefinery related


### Summary of all things going on in CodeRefinery

- Train-the-trainer workshop series: August 13, 20, 27, and September 3
- CodeRefinery workshop August 27-29, onsite in Gothenburg
- CodeRefinery workshop in September 10-12 and 17-19
- Build systems course and hackathon October 8-11 and 15-17, lead by PDC/KTH Stockholm
- Smaller training events next to summer schools (European Light Field Imaging Workshop in Sozopol Bulgaria, 25 – 27 June 2024 and PDC summer school 2024 on Aug 19)
- Post-workshop survey blog-post
- Chat reorganization
- Weekly chat digest
- Ambassador program: https://coderefinery.github.io/manuals/ambassadors/
- Citable lessons: Blog post in preparation together with Carpentries
- Weekly co-working sessions
- [Project board](https://github.com/orgs/coderefinery/projects/7)
- Governance
- GitLab future


### Social media summary

```
Team meeting summary 2024-06-17

This was our last topical weekly meeting before the summer break but we will continue our weekly co-working sessions every Monday throughout July.

We concluded the first half of 2024 by sharing small or large success stories from our non-CodeRefinery work which was a fun way to learn what our colleagues are working on: really interesting projects.

See you in August at our train-the-trainer workshop! Happy (northern hemisphere) mid-summer!
```


### We restart again in August


---

## 2024-06-10 CodeRefinery in half a day

- What should be in there if you only had half a day?
   - to be tested at  https://elfi2024.eu/ 
   - take modular code live demo and develop that further
     - grow a tiny project into something larger
     - containerize it
     - turning it into a workflow
     - choice of license
     - put it on github? doing the first commit in the terminal/editor might be easier to follow than on github.
     - cheatsheet
     - publishing
   - exercises could be:
     - talking about topics/questions
     - during discussion sessions, more experienced participants could share their experiences with their groups
   - if we take lessons that we have as starting point:
     - intro to git
     - collaborative git
     - social coding 

- Instructor training
    - CodeRefinery train the trainer in Aug/Sep plan: 
        - 13.8 Episode 1: Lesson template and development, post-workshop survey (aka the source for main changes)
        - 20.8 Episode 2: A typical CodeRefinery workshop: overview, installation, onboarding, roles, helpers,  co-teaching, screenshare, sound, collaborative doc
        - 27.8 Episode 3: Teaching philosophies, computational thinking (NEW!), personal teaching gems (NEW!)
        - 3.9 Episode 4: Streaming, video editing
    - EuroCC Best practices in HPC training in Oct (2 days between: 21.-23.10)
        - targeting EuroCC network: NCCs and CoEs
        - participants: ~30
        - materials based on last year

---

## 2024-06-03 The future of the CodeRefinery project
or "in-person retreat wrapup"

- Welcome and introduction

- Current funding situation
  - Mostly in-kind. 0.9 FTE funded by NeIC until Feb 2025 for project management and community management.
  - GitLab services funded by NeIC and operated by DeiC.

- CodeRefinery after Feb 2025
  - Externally funded or in-kind?
    - Initially: in-kind as now but our consortium should and will apply both towards national and international funding calls. 
  - 
  - Project or organization?
    - Team prefers: project and to recommend Digital Research Academy to those requests that our project cannot serve. NordForsk prefers: project.
    - RB will register a company (different name) so that we can invoice workshops on demand where the requestor wants to pay and the project cannot accept it or does not have resources. All output generated by that company will go back to CR open source.
  - Draft for a governance
    - https://github.com/coderefinery/coderefinery.org/pull/857
    - What will happen with this document?
      - Collect feedback from steering group next week
      - Start a working group to iterate it towards a v1.0 to become our strategy and governance for 2025.
  - "Will my organization participate after Feb 2025?"
    - The question we should ask: What is the strategy and what are the priorities for your organization? What is needed from CR to align CR's strategy and priorities better?

- Future of the GitLab service 
  - In discussion with DeiC about securing a follow-up.
  - RB's goal is to decouple this service from CodeRefinery.

- Workshop formats: Large online workshops or small in-person events?
  - Both!
  - There is interest in both and the project wants to support you in the workshop format that YOU are interested in.
  - Blog post draft: https://github.com/coderefinery/coderefinery.org/pull/832
  - RD: material should be made suitable for both and both formats encouraged/supported.

- Other blog posts from the Tromso week:
  - https://coderefinery.org/blog/

Summary social media post:
```
(write me)
```


---

## 2024-05-27 The CodeRefinery chat - a home for the community
or "Zulip chat cleanup" ;)

- Discuss merge and split of channels (previously called streams)
- Default channels for new members
- Start Zulip guide with tips and tricks collection

Document and starting point for this work: https://hackmd.io/@coderefinery/chat_cleanup

Social media summary:

> In todays meeting we discussed our community Zulip chat and how we could make it more welcoming/easy to use.
> In the upcoming weeks we will update the default and optional channels to fit the community better. Stay tuned and join us: https://coderefinery.zulipchat.com

## Project meeting at NeiC conference (in-person only) at 14.30 CEST
Other notes here: https://hackmd.io/VMpeN632Sli-or3kmzEfOQ


Open topics to discuss (round table):
- project board
- acknowledging people
- website updates
- report writing preparation
- governance
    - current partners need to see that document
    - new partners will want to know
- CR in half a day (4 events upcoming)
- what can be done to prepare for the workshop
- Future of CodeRefinery
    - what happens to website
    - who stays involved
    - GitLab
- Bring your own code sessions and project oriented lessons
- workshop
    - grow more
        - keep twice a year large workshop
        - other smaller things?
    - partner onboarding

### Outreach

- Think about target audience for workshop outreach 
    - Nordics mainly (not currently working there, so before going on, make it work better in Nordics)
    - Europe (timezone), + we already have partners
    - Aalto and NAISS works well
- Wish for specific roles, who does what 
- copy-pasteable texts for workshop outreach
 -> project board (clear tasks, timing, urgency, assignees)

- Workshop outreach - what is needed to make this a small task
    - List of places to send emails to (!)
        - country, organizations, people 
        - preferably with email addresses
        - > Starting point exists (RB)
    - Page with text about the workshop
        - workshop page has long/short
        - maybe one page in less words?
        - 3 templates (easy scaling later): 
            - who are we? context? not-for-profit, audience, support by X (eg Aalto in Finland)
            - course description, course updates
            - for recurring situations (FYI: CR workshop coming up again on XX)
    - Info on ECTS
    - Template for the outreach email

### Website updates: 
- NEWS section: when is next workshop, link to newsletter as long as there is no workshop page
- How and why to join chat
- Newsletter
- "used/supported by" - to make the website look legit
- New column? (to have this info visible on top of page): How to contact us/get in touch
    - also our sponsors/collaborators "used by"
    - technically: no problem!
    - Maybe not extra column but this content should go somewhere, lets experiment
- Pictures with words instead of lots of text:  https://digital-research.academy/
    - longer term updates, not now "putting out fires"
- RSHour: RB will update the page
    - Could Nordic-RSE take over, to get more people involved?
        - assigment for upcoming topics
    - Needs main coordinator/administration!
    - Goal is to low barrier invite people for shows
> Push directly for uncontroversial content things :) 

- Feedback from NL: make it easier to embed CR in their curriculum
    - Make possible to have own registration
    - Make possible to have own ECTS scheme
    - For us during workshop: Be aware: For some people our workshop might be part of a bigger thing
    - Current hurdle?
        - we have already removed many hurdles
        - no bigger ones 
            




## 2024-05-20 no meeting

## 2024-05-13 CodeRefinery Ambassador program

- Introduction round
    - Name
    - Community connections
    - What connects you to CodeRefinery
    - Would you like to be more involved in the project?

- Ambassadors to website
    - Raphaela Heil (Uppsala, Sweden), raphaela.m.heil@gmail.com (without affiliation for now)

- Short intro: What's the CodeRefinery ambassador program?
    - https://coderefinery.github.io/manuals/ambassadors/
    - https://coderefinery.org/join/individuals/#coderefinery-ambassador

- Collecting needs and wishes of ambassadors

- Events
    - Next workshop: 10.-12.9 + 17.-19.9.24
    - Train-the-trainer: August/Sep
    - Co-working sessions: Starting end of May, probably Monday afternoon
    - Want more ambassador calls?

- What we can offer:
    - A chance to influence the future of the project
    - Visibility in social media and on our webpage
    - Weekly community news
    - Support for organizing local events or other activities


Social media summary:

> We held our first CodeRefinery ambassador call today and discussed the starting program and how we could support ambassadors. First was to provide motivations with our changes to lesson material, so that one could link to it. And another one was the idea of having a poster about the project/workshops that could be put up in organizations. We'll work on that!
We'll soon also update our [community page](https://coderefinery.org/about/contributors/), where you can then also find our Ambassadors. 
Want to be mentioned there? Join our chat and let us know in #general > CodeRefinery ambassador ; also if you have any more suggestions on how we can support you do your thing.

## 2024-05-06 Autumn CodeRefinery workshop

- Introductions
    - previous role (if applicable)
    - interested in ...
- Format
    - last workshop 
        - week 1 lecture + exercise mix
        - week 2 lecture + demo only
    - previous workshops
        - both weeks: lectures + exercise mix
    - next workshop: 
        - keep same as last workshop (week 1: mix; week 2: demo)
            - encourage "bring your own code" and garage sessions, bring your own classroom
- Dates
    - other related training: Train-the-trainer: August/September 2024
    - 10.-12.9 & 17.-19.9
    - these are the dates
- Roles
    - Are all role descriptions up to date?
        - https://coderefinery.github.io/manuals/roles-overview/
            - (Learner)
            - (Team leader)
            - Instructor
                - RD
                - BL
                - JH
                - SR
                - DP..
                - ..
            - (Expert helper) → old role involved breakout rooms, now more about answering questions in notes
                - RD
                - DP
                - AV
            - (HackMD manager) → "Notes Manager"
                - BL
            - Host
                - RD
            - Director
                - RD
            - Broadcaster
                - RD
            - Registration coordinators
                - EG
            - Instructor coordinators
                - EG
            - Outreach and marketing coordinators
                - EG
                - DP
            - Team lead/exercise coordinators
                - EG
                - AV
            - (Video editor)
                - RD

- Lesson update needs? -> Co-working times?
    - after team meetings?
    - try-out co-working time 
- Reaching out to find partners/local hosts
    - direct email
        - own eventpage -> get mention on webpage ("partnership status")
        - manual page for in-person room
    - EuroCC, etc

### AOB

- Shall we set a deadline for reviewing the Tromsø-in-person event contributions to CR web. 
    - topical meeting

Social media summary:

> #CodeRefinery team meeting 2024 May 6: Today's topic was the  next CodeRefinery #workshop.  We have coordAinators, so it's a go. Dates will be 10.-12.9 & 17.-19.9.2024, we will stick to the same format as the last one. This time we want to especially emphasize the connection to universities/groups to collaborate with us, advertise the workshop or have their audience attend, and provide local support afterwards. Join us: https://coderefinery.org/join/
> 
> Upcoming tasks: create workshop webpage, refine our role descriptions so that others can take part and lesson material updates. 

## 2024-04-29 Train-the-trainer discussion

:::warning
Notes from this meeting moved to: https://hackmd.io/@coderefinery/community_teaching
:::

- AOB
    - Could Radovan explain a little about governanace document
       - I will schedule meetings and involve those who raised interest but I did not have time. April was so busy. But the meetings won't happen before June since also May is full. But it's not forgotten. Starting point is the blog post from the Tromso session.
       - From Norwegian Ai Cloud side (Buket that Radovan met) is preparing a proposal as well. in summary we would allocate 50K Nok to be paid to CR, what we ask in return is not clear yet. 
       - > CR meeting in June
    
Social media summary:

We brainstormed the content for a CodeRefinery train-the-trainer training ("what makes our training special?"), decided that we'll pilot a spread out training on four tuesdays in August & September. We also discussed the learning objectives and target audience, and collected a first set of instructors. Get involved on our zulip chat: CodeRefinery stream > community teaching (instructor training) 


## 2024-04-22

- In-person meeting summary reports have been published as [blogposts](https://coderefinery.org/blog/), any comments or questions?
    - Any action points that should be moved to the task board?
      - citable lessons
      - working group to move the governance draft forward 
      - summary for social media
          - one at a time few days apart
          - interaction possibility

- A suggestion: "The CodeRefinery meeting of the future"
    - no information dissemination (use chat (and with that weekly summaries, which reaches people by email too))
    - topical; topics owned by the community
    - task forces where needed/identified
    - open and accessible for all 
    - facilitated discussion
    - output, action points

- rather less often?
- split time between maintenance and topical?
- possible topics:
    - planning train the trainer event (29.4)
    - planning next autumn workshop (6.5)
    - focus on a particular lesson
    - progress report from citable lessons and help needed
    - project governance
    - outreach
    - ..
    - ..

- week in advance topic suggestion
    - we would announce a topic one week in advance

- Social media summary
```
Team meeting summary 2024-04-22

We have a couple of new blog posts and will highlight them in separate social media posts.

And we have discussed "the CodeRefinery meeting of the future". Should we make them more topical and move information dissemination to chat and email digest?

We will try it! Next Monday (Apr 29) we will work on planning the next train the trainer event.
```


## 2024-04-15

- Task board in CodeRefinery GitHub organization: https://github.com/orgs/coderefinery/projects/7, add tasks, ask about tasks, assign yourself :) 

- ACM HPC special interest group education chapter has an "Educational Award For Outstanding Contribution to Computational Science Education" -> let's nominate @Radovan Bast for the CodeRefinery project.
    - info on award: https://sighpceducation.acm.org/events/award24_nominations/
    - please help filling in (bullet points or texts): https://sighpceducation.acm.org/events/award24_nominations/ https://hackmd.io/@coderefinery/acm_hpcsig_edu_nomiation

- Datefinding for CR workshop and train the trainer: https://coderefinery.zulipchat.com/#narrow/stream/135843-workshops/topic/Fall.202024.20workshops.2C.20courses.2C.20conferences -> please add your dates

- Reminder to prepare CR in-person meeting summaries; help needed?

- TTT4HPC course starts tomorrow
  - https://scicomp.aalto.fi/training/scip/ttt4hpc-2024/
  - please add questions or points to discuss


## 2024-04-08 Community call 

**Topic: CodeRefinery community**

Join us for a discussion about expectations, ideas, dreams and challenges in onboarding new people to the CodeRefinery community. Have any questions, you always wanted to ask about CodeRefinery? - bring them :) 

- The CodeRefinery project: https://coderefinery.org/
- Roles
    - Team (your organization provides you in-kind to the project; you join as volunteer; weekly meetings),
    - Workshop related:
        - Instructors (same as above + people that enjoy teaching with us and do so once in a while), 
        - Helpers (Bring your own classroom), 
        - Advertisement partners
    - Ambassadors
        - Anyone interested in the project
        - Talk about the project, workshops in your community
            - Materials:
                - Presentations: https://github.com/coderefinery/presentations
                - Posters: https://github.com/coderefinery/posters
                - Artwork: https://github.com/coderefinery/coderefinery-artwork
                - Proposals: https://github.com/coderefinery/reports-and-proposals
            - Stickers (ask us! We have some in stashed in many countries ;) ) 
        - Local communities
    
- Tasks
    - Task board in CodeRefinery GitHub organization: https://github.com/orgs/coderefinery/projects/7
- What should we change in outreach to attract more people to community calls?
    - email to mailing list
    - more personalized emails but do we want to keep track of a list?
- Open questions/discussion
- Social media summary
```quote
Community call summary 2024-04-08

This was our first community call since some time. We have discussed
ideas for an ambassador program where we can send stickers
and t-shirts to those who promote the project and the workshop.

The weekly chat digest is a success and we plan to open it for everybody who wishes to get weekly emails summarizing the community chat.

We have a project board on GitHub! Now it is easier to find a starting point if you want to help and only have one hour time: https://coderefinery.org/tasks/
```


TODO:
- add picture of iron-on, sticker, embroidery once we have it; stickers: https://coderefinery.zulipchat.com/#narrow/stream/215460-coderefinery/topic/t-shirts/near/431981255
- (RB) contact local organizers from last 1-2 workshops as part of workshop wrapup
- email to mailing list inviting persons to contact us if they want to be ambassadors? -> newsletter? after 19th, (all) draft: https://hackmd.io/@coderefinery/newsletter_april24 
- :heavy_checkmark: add how to contact us: chat (SW to add to coderefinery webpage)
- :heavy_checkmark: open weekly news to everyone: https://coderefinery.zulipchat.com/#narrow/stream/119813-announce/topic/Weekly.20chat.20summary
- :heavy_checkmark: collect conference and workshop dates of partners -> to find date for fall workshop: https://coderefinery.zulipchat.com/#narrow/stream/135843-workshops/topic/Fall.202024.20workshops.2C.20courses.2C.20conferences



## 2024-04-01

Easter Monday - no team meeting!

Happy holidays everyone :rabbit2: 

Next week: Community call: https://hackmd.io/@coderefinery/community-call

## 2024-03-25

- Intro for new people :sunflower: 
   - best way to start: https://coderefinery.zulipchat.com/
   - community calls with focus on new members. next: April 8 (same time as today)
   - https://coderefinery.org/tasks/
   - https://coderefinery.github.io/manuals/onboarding/

- Next week no team meeting
   - https://github.com/coderefinery/calendar/commit/14fea70011bebefa71653246ac76eabc08dbe314
   - Calendar instructions: https://coderefinery.org/calendars/

- Chat digest: how do you like it? Thanks to SW
  - link: https://postit.csc.fi/sympa/subscribe/coderefinery-team 

- Workshop
  - lessons learned: https://coderefinery.zulipchat.com/#narrow/stream/316508-tools-workshop/topic/lessons.20learned
  - bring your own code sessions this and next week; anybody wants to join and unsure how/where?
  - exercise repos will stay until May 1 (because of certificates)

- Newsletter has moved to https://postit.csc.fi/sympa/subscribe/coderefinery
  - please subscribe (different from coderefinery-team!)
  - ~90 subscribers
  - RB emailed to all contacts from our old TinyLetter newsletter

- Tromso meeting week follow-up
  - all session leads, please prepare a summary for the session that you were leading, ideally in the form of a blog post which does not have to be long
      - blog: https://github.com/coderefinery/coderefinery.org/tree/main/content/blog
  - Deadline?
    - April 15 

- NeIC conference and NeIC all-hands meeting travel budget
  - If you would like to attend, there is now some extra travel budget; please ask RB for details 
  - https://indico.neic.no/event/259/
  - Please write to radovan.bast@uit.no

- Social media summary

```
Team meeting summary 2024-03-25

We are post-processing the past two #CodeRefinery course weeks and look forward to bring-your-own-code sessions tomorrow and a week after!

We have a new newsletter solution: https://coderefinery.org/about/newsletter/
```



## 2024-03-18

- CodeRefinery workshop
  - most important lessons learned from week 1?
      - [SR] I was following on twitch and the music is a nice touch. But felt the delay is little too long.
          - It will be nice to inform when the actual lesson starts. e.g.a timer
            - we used the "slide" feature 
          - Is it possible to inclue some detail about where on the lsson we are. Technically should be possible but could be too much work for director
    - lesson change required to change what we ask for for certificates
  - what should we focus on for week 2?

- Citable lessons
  - RB will restart on this after workshop, please reach out if you want to participate
  - Goal: use Zenodo API and GitHub Actions to upload pdf when creating lesson release

- Post-workshop survey blog
  - work in progress, to be published soon

- Governance as basis for future collaboration and funding applications
  - let's start a working group on this. if you are interested in joining, please reach out to RB (chat/email) 
      - Sabry would like to join and will send a ping

- Newsletter
  - RB will send out an email to all subscribers from the former mailing list
  - Please subscribe here: https://postit.csc.fi/sympa/subscribe/coderefinery
  - If you want to help out drafting email text, please see chat
- The workflow lesson
    - not listed in  https://coderefinery.org/workshops/upcoming/    


- Social media summary

Team meeting summary 2024-03-18

We discussed lessons learned from the first #CodeRefinery workshop week and what next steps to focus on for the second course week starting tomorrow.

One thing to improve: indicate on course stream even clearer whether we are in a break or exercise session and when the stream will restart.


## 2024-03-11

- CodeRefinery workshop
  - any contributor missing on the event page?
    - https://coderefinery.github.io/2024-03-12-workshop/ 
  - anybody who has time to help and does not know where/how?
    - go through git-intro lesson and open issues 
  - who will help answering questions and is not listed on workshop webpage?
    - collaborative document: https://notes.coderefinery.org/workshop-2024-march 
  - Please critically review: https://github.com/coderefinery/workshop-intro/pull/40
  - Add icebreaker suggestions to be used during workshop: https://hackmd.io/@coderefinery/icebreakers
  - Each workshop day will be introduced by SW (except day 4, introduced by RD)

- After workshop
  - each session lead from Tromso meeting, please write a short summary of your session

- NeIC conference and all-hands meeting: who plans to go?
    - early-bird ends Mar 15 
    - SW no, only if have to.

**Upcoming events and CR outreach (add your own!):** 

- Tuesday tools and techniques for HPC (TTT4HPC) collaborative workshop, organized by Enrico 
- [Dagstuhl seminar: Research Software Engineering: Bridging Knowledge Gaps](https://www.dagstuhl.de/seminars/seminar-calendar/seminar-details/24161) (SW)
- SIGHPC Education chapter talk on CodeRefinery: 25.4 16 EET (RB, SW) 
- [PASC](https://pasc24.pasc-conference.org/) -> CodeRefinery poster (SW, looking for funding)
- [ISC](https://www.isc-hpc.com/) -> No direct CR contribution, but some CR people have contributions in other forums
    - :heavy_check_mark: (bof116s1) HPC Outreach: Telling our Stories of HPC in Science (SW)
    - :heavy_check_mark: (bof120s1) Developing a Sustainable Future for HPC and RSE Skills: Training Pathways and Structures (SW)
    - :heavy_check_mark: [RSE in HPC -  workshop](https://www.rse-hpc.org/) on "CodeRefinery: my gateway into RSE" (SW)
Social media summary post:
```
Team meeting summary 2024-03-11

Workshop #CodeRefinery starts tomorrow and we are busy ironing out remaining issues and are looking forward to trying out our completely revised lesson material. You can still sign up, also just for a part: https://coderefinery.github.io/2024-03-12-workshop/
```


## 2024-03-04

**Tromsø meetup findings**
- [Finance plan session summary](https://hackmd.io/@coderefinery/finance-plan-ws-summary)
- Onboarding session summary coming soon (SW says sorry for delay!) -> "helper" onboarding for the workshop happnening tomorrow and Thu, feel free to hang around :) 
- Event page: https://hackmd.io/@coderefinery/in-person-retreat-2024
- https://hackmd.io/@coderefinery/finance-plan-ws-summary
- We have summarized each topic to social media: https://fosstodon.org/@coderefinery
- Follow-up: blog posts and lesson updates

**Workshop preparation**
- New install instructions: https://coderefinery.github.io/installation/
  - How you can help:
    - Read them, try them
    - Give feedback
    - Take issues or add issues: https://github.com/coderefinery/installation/issues
- Git lesson rewrite: RB will hopefully have something by Tue/Wed
- On-boarding sessions

**Steering group meeting**
- Just before this team meeting
- RB will give impressions and summary






## 2024-02-26

:::info
Part of the team already in Tromsø, no team meeting
:::


## 2024-02-19

**CR poster**
- :rotating_light: Feedback wanted: https://coderefinery.zulipchat.com/user_uploads/4219/vupbOZYbHBGVtttvMHRHm84x/CodeRefinery_poster_physicsDays2024_draft.png
    - Little too much text for my liking 
    - QR code for home page and/or email
    - Better to reduce number of colors and stay within CR palette  

**Chat digest**
- :rotating_light: Please answer the polls: 
    - https://coderefinery.zulipchat.com/#narrow/stream/215460-coderefinery/topic/team.20meeting/near/421596962
    - https://coderefinery.zulipchat.com/#narrow/stream/215460-coderefinery/topic/team.20meeting/near/421597062
- useful not only for team but in the longer term also for social media and on-boarding new project members


**workshop**
- :mega: organization info event planning status
    - not an event, but a blogpost
    - planning happening here: https://hackmd.io/@coderefinery/org_info
- :mega: instructor info event planning status
    - not an event, but a video recording/blogpost
    - planning happening here: https://hackmd.io/@coderefinery/instructor_info
- :rotating_light: roles distribution
    - RB: instructor and registration coordinator
    - SW: onboarding prep support
    - RD: director, stream stuff, video production +1
    - other roles: **teaching**, HackMD support, in person room hosts, etc
    - general host role for each day (3rd person on stream who is not teaching at that time)
    - JH: HackMD editor during days 1, 2, and 3
    - indicate interest in Zulip or send PR to workshop website: https://github.com/coderefinery/2024-03-12-workshop
- :mega: post-workshop survey (brief overview, blog post in preparation)

**retreat**
- :mega: Topics distributed: https://hackmd.io/@coderefinery/in-person-retreat-2024
- :mega: temproary channel for retreat related important discussion: https://coderefinery.zulipchat.com/#narrow/stream/425463-CR-retreat


## 2024-02-12

- [Onboarding new people](https://coderefinery.github.io/manuals/onboarding/)
- Which topic would you like to teach in march workshop? Or other role?
    - EG + SW: Reproducibility
    - RD: happy with all basic git stuff, or testing.  Also doing stream stuff.
    - BL: git
    - DP: day3 (have to attend a mandatory 2-days meeting in week2 at my Uni). Happy to contrbute any lesson development
    - MJ: Can do Jupyter lesson 🎉
    - JH: Could take other role(s), e.g. HedgeDoc editor for one of the two weeks
- Two info meetings planned (TBD), one for potential new instructors, one for organizations
    - indicate interest in helping with either here: 
        - RB
        - MJ: I created some how to join stuff at some point so maybe I have some input
        - RD: interested..
        - DP : interested, but will confirm when the date is planned 
- Writing retreat agenda planning meeting on Tuesday 10-12 CET
  - same zoom as this one 
- What is your goal for the writing retreat (important info for agenda design)?
    - RD: How to support those doing outreach and community building.  Git lesson redesign work.
    - RB: setting up a governance so that we have a basis for future decisions about name, account, funding, collaborations
    - RB: redesign first workshop week and basically combine git and github without command line lessons into one
    - MJ: Different models on how to do money in and out
      - what should be free-of-charge? Everything?
      - what could behing paywall to fund operations? Or can we go with other funding?
    - discuss about "CodeRefinery days" at different campuses, focusing on info (this time not a training event)
- New tasks list in progress (github project board): https://github.com/orgs/coderefinery/projects/7
- Ideas about whether and how to provide the bring-your-own code sessions?
  - last time we probably did not describe it enough
  - different communities of supporters could work together and coordinate this better 
- Mastodon toot about this meeting:
```
Our March 12-21 workshop is coming near!  Mostly we are preparing for that in various forms, for example distributing lessons, outreach, re-organizing git lesson. If you want to get involved, now is the time! Let us know via XXX. Also planning for the future: The team will meet soon in Tromsö to discuss the future of the project. Any suggestions? -> Let us know!
```


## 2024-02-05

- Early plans for a Build Systems Hackathon, autumn 2024
    - Online with lectures and tutorials
    - Onsite with hackathon projects
    - Target audience: users? or support staff?
      - software developers for particular software
    - level? basic or intermediate or advanced?
      - intermediate 
    - Tentative dates are online Tue 8 Oct – Thu 10 Oct, half days 9 - 12, followed by  onsite KTH campus Tue 15 Oct – Thu 17 Oct, 9 - 16. 
    - please re-add the calendar invite (problem with the last one was that it started in 2023 so it went for all year every day; but I did not catch this problem as reviewer)
- meeting with [DRA](https://digital-research.academy/) tomorrow; goal?
    - suggestion: discuss what CR / DRA currently is and where we want to go to find synergies?
      - RB: +1. One thing I will suggest that we can forward requests from potential "clients" to them if we cannot provide the requested training ourselves. In other words: cooperation, not competition. Also happy to share and collaborate on any training material if helpful.
      - MJ: Present some CR future ideas and see if we can we find synergies (other than sharing material) eg. operation. What if CR people join DRA?
    - how to join?
        - ask SW, but there should maybe not be too many of us since there is only one Heidi
- Any feedback on workshop survey before sending it out?
  - https://nettskjema.no/a/post-workshop-survey
  - RB: I might add the "prize question" (add your email if you want to win tshirt/stickers) but I am unsure whether I have resources to really follow up. Already pre- and post-processing this will take lots of my time.
    - we add that: N random people will get stickers from us. Only ask for email address. This will be de-coupled from rest of data. 
- In-person meeting Tromso
  - https://hackmd.io/@coderefinery/in-person-retreat-2024
  - input on agenda?
    - allocate more time for CR future
    - parallelize: some people might not be interested in governance so offer something in parallel 
  - questions?
  - action point on RB and MJ: organize a meeting before the in-person meeting where we prepare for the future-governance plan
- March workshop
  - questions?
  - website and registration "soon" (just could not find the time yet)
- Nordic RSE conference (in-person) happens in Helsinki, right after NeIC conference


## 2023-01-29

- topical monthly community calls were requested - yes please also from me but it will require volunteering
    - Could be planned in in-person meeting?
- more social media presence - yes please also from me
    - both of above, need dedicated volunteer
    - check again in in-person meeting?
    - unclear what it is/will be about
- first workshop week: please help me deciding whether we should move it to web interface - i can then do most of the work
    - for beginners easier to follow
    - advanced: does not make sense to do everything on web
    - 2nd & 3rd day could switch from web to CLI (if wanted)
        - class could use web, instructions could also be provided for  CLI
    - dedicated meeting for previous teachers + interested people?
- please read https://coderefinery.org/blog/2024/01/24/project-future-concept-board/ (I need to make small fixes)
    - nice summary
    - important: what now, what comes from this? -> in-person meeting
    - from factilitation training POV:
        - next pick some of the most important ideas and start collecting solutions in a similar facilitated workshop
- any ideas where CR mailing list can move to? I have one more month to do that.
    - no ideas, what are requirements? 
    - has indico been used? was there a problem with that?
    - university/partner list?
    - Tool that Heidi Seibold is using? ConvertKit? might not be free?
    - Moosend, HubSpot, Constant Contact, Mailchimp, Brevo (formerly Sendinblue),  Campaign Monitor, AWeber, GetResponse, MailJet
        - No experience on any of these
- CR poster at [Physics Day '24 - Uni Helsinki](https://www.helsinki.fi/en/conferences/physics-days-2024/programme) (abstract DL 31.1), Aurelie (CSC) could present, help for abstract appreciated, someone interested and have time? -> https://github.com/coderefinery/reports-and-proposals/tree/Physics_day/conference_abstracts
- Fosstodon meeting summary:
  - Meeting summary 29.jan: Should we have more topical community calls where we especially invite others to join? (though all our meetings are open anyway)  Discussion on how to present week one of the course, all web or should we keep the CLI? We need to move our mailing list. Where to? Do you know: Who provides a good mailing list service?


## 2023-01-22

- meeting tomorrow (Tue) about CodeRefinery future
- in-person meeting in Tromso: https://hackmd.io/@coderefinery/in-person-retreat-2024
- March workshop
  - registration makes more clear that week 1 and week 2 are different
  - week 2: focus on demos and exercise traversal, not so much on making the groups "work"
  - encourage support for week 2 
  - infographics needed to make the registration easier/clearer
    - schedule a dedicated meeting to work on it
- Fosstodon meeting summary
  - Meeting summary: Quick one, mostly preparing for "coderefinery future" tomorrow, in-person writing retreat, and the workshop.  For the spring workshop, most likely: We focus on week 1 (git).  Week 2 will happen if we have enough (new) partners get involved to make it possible (yes, looking at you!).  And make it more clear that week 2 is very different than week 1, so prepare differently.


## 2023-01-15

- In-person planning event: Feb 26 - Mar 1, in Tromso
  - Practical info being added here: https://hackmd.io/@coderefinery/in-person-retreat-2024
- Video-meeting about CR future: Tue Jan 23, 10-11 CET; RB will add to CR calendar
- Spring workshop
  - 12-14.march for the first week - this much is very likely.
  - Big questions:
    - git week starts from the command line or from web?
    - starting with new repo or from existing?
    - one + one week or we keep the two weeks?
      - develop it so that it can be delivered separately 
    - if we want to keep the bring-your-classroom and want to engage helpers, we need to make week 2 more engaging
    - if we decouple weeks, also decouple install help
    - command line is concepts that apply to everything
    - week one: more branch design
  - Polls to write to chat:
    - adding a) web b) vscode c) nothing
      - remark: the web part is already partially there as alternative, not in all episodes but in many 
    - reordering a) clone-first  b) git init first (like it is now)
    - the second week: a) keep it but make more exercises b) organise it separately in some format
        - OR: edit the registration include some expectation management + separate :heavy_check_mark: for each week
- Summary fosstodon post:
  - In-person meetup confirmed 26Feb-01Mar.  Next week we have a special meeting about CodeRefinery future. (Let us know if you want to take part in either of these.)  Spring workshop still on track, week 1 is most certaintly 12-14Mar.  We'll revise week 1's git material to better match what people do these days, and somehow improve week 2 to better reflect the intrinsic difference in how it's taught.



## 2023-01-08

- In-person event
  - https://hackmd.io/@coderefinery/in-person-retreat-2024
  - Feb 26 - Mar 1 ?
  - RB suggestion: let's meet in Tromso?
    - easier for people to arrive and leave with more flexibility (2-4 overnights depending on preference)
    - renting a cabin makes transport more complicated if not everybody arrives and departs at the same time (cabins are sometimes 1-2 hours car ride away)
    - we are too small of a group to be alone in one of the standard places around Tromso so we anyway would have to share with other people
    - meeting rooms at university are "free"
    - there is a lot we can do outside and in town, more than if we are out in a cabin away from town
    - plenty of hiking and skiing and renting gear opportunities
    - we could do one of the dinners at RB's place
- Workflow course dates are set
  - Tu 16.4, 23.4, 7.5, 14.5
- Post-workshop survey to go out this week
  - Please test it: https://nettskjema.no/a/post-workshop-survey (all responses will be wiped before it is sent to participants)
- Workshop planning
  - RB's thoughts:
    - tending towards two events (Git and rest) since there is more interest for Git and it would make requirements clearer
    - start on web instead of command line
    - more puzzle-type (something like advent of code) but without creating barriers
    - try to make it more fun for staff to participate (we seem to have diminishing interest from organizations about in-kind)
    - record puzzle/exercise solutions and use them for marketing the event on social media
  - RD's thoughts:
    - Use existing week 1 dates for git, the rest... week by week?  week 2?
    - we can improve our async learning (videos, writing, guide) and call that a MOOC, even without much more work.  Maybe even tell people to watch that first?
    - Most important question: do we use the reserved dates?
  - TUD will this spring try own workshop based on CR material in MOOC format
- CR relation to other organizations/projects doing similar things (Carpentries, Better Scientific Software, INTERSECT, Digital Research Academy) -> focussed facilitated meeting to find CR team wishes?
  - RB will schedule 1-1 discussions with all team and steering group to hear about what is important for you and what the project should focus on for you and for your organization
- Staff changes
- Fosstodon summary
  - #CodeRefinery team meeting summary: Planning in-person meeting (likely in Tromsø, 26.feb-1.mar) where we will work on material and on project future. Planning upcoming workshop - perhaps separate week 1 (git) from week 2 (repro research) more?  Thinking of ways for outsiders to be able to request and fund dedicated workshops.  If any of these appeal to you, get in touch.


## 2023-12-11

- Lessons learned blog post: https://github.com/coderefinery/coderefinery.org/pull/812
  - please read, suggest/edit 
- Post-workshop survey: https://hackmd.io/@coderefinery/sep2023-post-ws-survey
  - please read, suggest/edit 
- In-person writing retreat 2024
  - please indicate your interest: https://hackmd.io/@coderefinery/in-person-retreat-2024
- Project mid-term presentation to NeIC board (Dec 15)
  - https://cicero.xyz/v3/remark/0.14.0/github.com/coderefinery/presentations/main/2023-neic-board.md/
  - 5 min presentation, 5 min discussion
- ISC proposals
  - probably BoF proposal with BSSW, InterSect, and UNIVERSE-HPC; RSE-related
  - for other proposals that are CodeRefinery related, let us share them on chat and also here: https://github.com/coderefinery/reports-and-proposals
- Next up
  - Citable lessons
  - GitLab survey and future 


Team meeting summary 2023-12-11

We are working on workshop/tutorial/BoF proposals for 2024. Very soon we will publish our lessons learned from our September workshop as a blog post. After new year we will send out a post-workshop survey to all 2022 and 2023 participants and we are fine-tuning it until then.



## 2023-12-04

- RB restarted planning writing retreat
  - please indicate your interest inside https://hackmd.io/@coderefinery/in-person-retreat-2024
- RB working on lessons learned blog post, draft hopefully ready today or tomorrow
- After blog post: work on citable lessons

- New idea: ISC 2024 tutorial: instructor training based on ENCCS instructor training

Mastodon post: With conference deadlines approaching the CodeRefinery team is preparing abstracts to spread the word about teaching practices and material development. Apart from the High Performance Computing world, Which forum should we share our experiences to?


## 2023-11-27

- MJ: Just a question that I wanted to ask:
    - Let's say CR can do whatever and however we want to... What is it that You want to (or don't want to) do for CR?
      - RB: great question. I plan to schedule 1-1 calls with all team and stakeholders and partners and ask almost exactly that :-). What I want to do for CR in 2024 is proposal writing and making it a motivating place to work and contribute to. I still believe in the in-kind model.
      - RD: Get a group of people at organizations to keep co-teaching like we have been (mass communication) - this is where I would focus.  Organizations can work on their own small-group support/teaching.  Another non-profit can support customized teaching (the more I read the more I am interested in working with DRA).
      - CR becomes a center of excellence where different sub-groups can come together and make things happen? Example: https://www.uib.no/en/bjerknes
      - TP: I'm sometimes wondering whether we should, after the big overview courses, offer specialised "topic" lectures, where sessions get expanded (maybe a 3 hour course on a topic if interest for the topic was high enough in the course)

- Workflows course
  - https://hackmd.io/@coderefinery/workflowsdevday
  - Ask Enrico to accept title of "workshop lead" and push it forward.
- SciComp/HPC Kickstart course
  - 4-6 June 2024, afternoons.  A lot like before.
- Summary toot for Fosstodon:
   - "Let's say #CodeRefinery can do whatever and however we want to... What is it that you want to (or don't want to) do for CR?" - we discussed this question. And we discussed a #WorkflowsCourse for 2024 (practical examples from us, of everything put together) - anyone want to help prepare this?


## 2023-11-20

* next workshop
    * no consensus about format etc
* MOOC
    * how to keep track of numbers?
    * progress tracking good
    * Isn't CR already a MOOC? yes, maybe
    * framework/platform should not be too constraining with format
        * so that all bits and pieces going into the MOOC can also be re-used outside of it
* Greetings from SC
    * CR part of RSE in HPC workshop
        * SW in panel on mentoring and training
    * RSH part of "Scientific Software and the People Who Make It Happen: Building Communities of Practice" 
        * RB had lightning talk on RSH
    * SW co-organized pathfinding in HPC training BoF
        * news to come
    * CR had meeting with INTERSECT, BSSW, Europe-HPC (I think it was called, will check and update)
    * HPC Carpentries asked everyone to contribute back when using their materials

Weekly post:
Team meeting summary 2023-11-20: We are waiting for more of the team to be back from vacation, but there were many good ideas about our future from the #SuperComputing conference last week.  We have good materials, but need to figure out how to best use and share them in the future. #CodeRefinery



## 2023-11-13
- Decide dates for 2024 CR workshops
  - Spring
    - FI: school holiday 19Feb-23Feb (+ two later weeks in northern regions)
    - SE: school holiday 19Feb-23Feb, 26Feb-1Mar
    - Oslo: 19-23 Feb, Norland: 27feb-3mar, TromsOgFM: 6feb-10feb
  - Autumn
    - FI: not yet decided, likely in november: https://www.hel.fi/en/childhood-and-education/school-term-dates-and-holidays
  - so **12-14mar and 19-21mar** are candidate dates
    - Reserve these dates and second week (and first?) might be extended to a one-lesson-per-week format.
- Workflows course dates?
  - Enrico is on it.
  - Can we use it?
- 
- CR formats?
  - Is CodeRefinery a MOOC already?
  - RD hasn't used the Aalto mycourses (moodle) system much
  - Aplus is developed in CS at Aalto https://apluslms.github.io/ https://plus.cs.aalto.fi/CS-E4004/2020/
  - Who's interested in making this a MOOC?
    - How does making a MOOC contribute to the sustainability?  Needs a sustainability plan.
    - Does giving credits unlock any funding for us?  We'd have to be part of a university then somehow.
      - EuroHPC masters?
      - Or moving it onto a commercial MOOC platform?  But then we lose academic audience/non-profit status.  And may have difficulties managing the conflict of interest with our current employers.
    - Talk to SR

Summary social media post:
CodeRefinery meeting summary 13 Nov 2023: Looking at holiday dates, we think 12-14 and 19-21 March 2024 might work.  Not confirmed yet, and we might change the format (for example one lesson per weeek). When talking about a long-term plan, we were wondering if the public MOOC platforms might provide a sustainable funding source (not changing materials being primarily open-source, of course).

Second social media post [note: make the poll multi-select by clicking on the bullet point]:
What do you think of the current CodeRefinery livestream format?  (public materials, public periodic livestreams for teaching + exercise sessions, public video archives).  What could be added to this?  Please reply with other thoughts and ideas not listed below.
- [ ] Everything is mostly good as it is
- [ ] Add MOOC platform for exercises and certificates
- [ ] Split the livestream into different lessons in different weeks
- [ ] Focus more on in-person interaction


## 2023-11-06

- How can we avoid course overlap in future?
  - own spreadsheet?
  - or a blog post where we share dates?
    - I think some sort of authorative blog post that points to where we are scheduling is good anyway. "If you want to not conflict with our community, see here."
  - or one of the many emerging training portals
    - https://www.eurocc-access.eu/services/training/
    - https://hpc-portal.eu
  - https://coderefinery.github.io/calendar/
  - We can promote our calender by some minimum standards: standards of openness, fitting together, etc.
- Discussing format: MOOC vs "normal workshop"
  - we thought that it would be important to allow project participants to shape different versions of CodeRefinery
  - is CodeRefinery a team? or a brand? or both? 
  - https://hackmd.io/@coderefinery/cr_ws_future
  - https://hackmd.io/@coderefinery/cr-future-ideas
- (decide dates moved to next week)
- Decide dates for 2024 instructor training
- Focus areas for RB:
  - document what we have done
  - lessons learned blog post
  - citable lessons
  - report about presentations
  - report about participation statistics
  - mid-term report
  - reflect about format
      - https://hackmd.io/@coderefinery/cr_ws_future
  - reflect about future of the project 
      - https://hackmd.io/@coderefinery/cr-future-ideas
  - in-person meeting planning
      - https://hackmd.io/@coderefinery/in-person-retreat-2024
- Chairing next team calls (RB will be at conference and then vacation)

Summary tweet: Today, we talked just a bit about #PythonForSciComp starting tomorrow (follow @SciCompAalto@fosstodon.org) and then had a very long discussion about what we'd like for CodeRefinery for the future: MOOCs?  In-person?  YouTuber/Streamer?  We'd have people interested in all of these and what unifies us is the material. If you are interested in using CodeRefinery material for any of these, get in touch and join our upcoming meetings. #coderefinery


## 2023-10-30

- citable lessons: few people meet on Wednesday about it, you can join
- lessons learned blog-post: RB will start writing tomorrow afternoon after a meeting with TU Delft on this topic 
- focus for next months: sustainability plans and workshop format
- ENCCS instructor training: https://enccs.github.io/instructor-training/
- Proposed plan:
  - set tentative workshop dates for 2024 (subject to change, maybe week 2 could turn into one/week)
  - set tentative "instructor training" dates.  Limit 5-10 learners.
    - "Like how CodeRefinery works?  Join us for the next workshop in teaching. Come to instructor training: two focuses, learn how to be co-instructor and learn how to apply our online teaching stuff to your own work."
  - Reach out to instructors/organizations.  Un-block their teaching and invite them to instructor training.
    - Why for them?  Support CodeRefinery (help their)
- By next week: 
  - look at school vacations NO/SE/FI/DK and find those that work.  Also bring in any other requests, and we see.

Summary toot:

We discussed today this question: How can we make it easier for those who want to co-organize and co-teach with us to participate who might be worried that they "are not paid to do this"? How can we convince their management? Also hoping to host a "instuctor training" meeting early 2024 to spread our online teaching + co-instructing techniques.


---

## 2023-10-23

- Idea at RISE (Sweden): "software development bootcamp"
  - 2 week program with half-days, starting Nov 6
  - combining CR program with other lessons 
- We discussed collaboration opportunities with Norwegian AI cloud
- How do we balance work-life until end of 2023?
- Wrapping up the Sep workshop
  - in progress (blog post, stats, survey)
- CodeRefinery mid-term report
  - Due Dec 15
- Citable lessons

---

## 2023-10-16

* New team meeting attendees
* What's our long-term vision now
    * continuing workshops twice a year
    * management takes time/dedicated person
* New time for team meeting?
    * -> add your vote: https://coderefinery.zulipchat.com/#narrow/stream/215460-coderefinery/topic/team.20meeting/near/395568998
* No participants for bring-your-own-code sessions
    * Needs some re-thinking
* Reviving "CR relation to carpentries" discussion
    * indicate interest: https://coderefinery.zulipchat.com/#narrow/stream/215460-coderefinery/topic/relation.20to.20carpentries
    * testing Carpentries workbench build with our materials to be done
    * meeting with Toby Hodges in Nov?
    * Sabry was teaching in https://swcarpentry.github.io/shell-novice/ last week. The Caeperntries lesson format has moved in to something terrible 
        * To make a small edit it 
    * Dhanya also think that the coderefinery lessons are better to teach and navigate
    * We should also not there are lot of lessons stuck there.  E.g HPC capentry is in the incubator for the past 6 years.
    * We can not have CR format in capentries as there is CI/CD that checks the format. 
* Creating citable lesson format: follow https://hackmd.io/@coderefinery/citable-lessons and https://coderefinery.zulipchat.com/#narrow/stream/136238-lessons/topic/citable.20lessons (Wei Li from ENCCS asked about this)
* Python for Scicomp course marketing (https://scicomp.aalto.fi/training/scip/python-for-scicomp-2023/)
    * Aalto organizes
    * teachers from other partners
    * https://coderefinery.org/about/partners/
* summary toot
    * Continuing thinking about the future -> see chat

## 2023-10-09

- "bring your own code" session later today, 15 CEST, same zoom as this one
  - last week no learners showed up
  - RD plans on dropping by (maybe a bit late because of other thing that might go over)
- citable lessons
  - back on RB's todo list; if you want to help, please reach out
- let us all update https://coderefinery.org/tasks/
- workshop survey: comment on https://hackmd.io/@coderefinery/sep2023-post-ws-survey
- lessons learned blog post
  - RB will draft soon, please add bullet points to chat
  - or take the lead on drafting is somebody is interested
  - #tools-workshop>lessons learned
- new time slot for this meeting: please vote in chat
- next workshop 2024 focus:
  - improving/simplifying the format
  - collecting feedback
  - sustainability
  - HackMD for ideas: https://hackmd.io/@coderefinery/cr_ws_future
- workshops for 2024
  - build tools
  - "workflows" 
- writing-retreat early 2024
  - RB will take the lead on planning
  - but might take a week or two more before I can start with 
- Discussion about videos: https://hackmd.io/@coderefinery/cr-videos
  - low-effort starting point idea: we record going through all exercises 
- AOB
- summary toot:
    - We're thinking towards 2024 now.
    - drafting survey for the recent workshop feedback.
    - python for scientific computing - 
    - thinking about 2024
    - build tools
    - workflows course



## 2023-10-02

- "bring your own code" session later today, 15 CEST, same zoom as this one
  - first time we try this
  - who will lead this session? 
      - SW can host 
  - workshop notes can be used if there is too many people
- blog post about lessons learned from workshop?
  - everybody: please look at chat in "lessons learned" under #tools-workshop and add point 
  - starting point: "lessons learned" topic on chat
  - goal: one page that can serve as organizational memory 
- post-workshop survey?
  - starting point and past: https://github.com/coderefinery/post-workshop-survey 
    * keep it short, 5 min 
    * sticker prizes? :D 
    * ask about tools we were missing?
    * consider asking about zoom
- publishing viewing numbers for reporting
  - RD: stream stats are in the repo, twitch views also there
  - RB: unsure how to credit exercise leaders
- writing-retreat early 2024: RB will take the lead on planning unless somebody else wants to
- scheduling poll to check whether Monday meeting is still the best for all will be sent out soon
   - RB will place on chat

- Mastodon summary post:

Team meeting summary 2023-10-02

Monday Oct 9 at 15:00 CEST we offer our second "Bring your own code session": https://coderefinery.github.io/2023-09-19-workshop/#schedule

Here are some ideas for what we can work on together:
- Together browsing code and giving tips for improvement 
- Help organizing your Git repo
- Need help modularizing? Where to start.
- "I got code from somebody before me. Please help."
- "I want to publish code, do I have everything that is needed?"
- Unsure which tools to use?

Looking forward to seeing you there! Please reach out to support@coderefinery.org if you are unsure how to join.


## 2023-09-25

- how to adjust input/output levels
  - RB uses pulsemixer 
- the workshop
    - improvements already for this week?
        - leave out Zoom if no requests?
- if we send out an email today about dropping Zoom, what else should go into the email?
- lesson preparation
  - anything to clarify for jupyter lesson?
    - check whether Binder still works
    - MJ will present the JupyterLab and notebook interface
    - In general MJ can screenshare
  - any other lesson? 
- Mastodon summary toot
  - We have a successful first workshop week behind us (almost 500 views on day 1). This week is like a mini-seminar
    series containing topics related to reproducibility and reusability. You are welcome to join, also just for a part of it: https://coderefinery.github.io/2023-09-19-workshop/.
    Many lessons received significant improvements over the last days and weeks.
- writing retreat
  - in 2024. planning will re-start after workshop. now RB has no time to plan that.


## 2023-09-18

- Team meeting minutes archived
- H1/2023 in https://hackmd.io/@coderefinery/cr-team-meeting-archive-01-06-2023
- 2022 in https://hackmd.io/@coderefinery/cr-team-meeting-archive-2022
  - Maybe git repo better?
    - Git repo later, don't delete yet
- Workshop starts tomorrow ([Planning doc](Workshop-2023-Sep))
  - Do we have somebody who can host Zoom? (at least day 1 and 2). What this means:
    - either having host key or connecting 30 minutes before workshop to become host
    - screen-share Matias's how-to-zoom slide
    - EG maybe, we will check
  - Who do we have to answer collaborative document? (at least day 1 and 2). What this means:
    - editing questions
    - archiving questions to keep document short and responsive
    - Tue: DI with support from DP
    - Wed: JH with support from DP
    - Thu: RB
  - Git intro going through re-design. Biggest change is to also offer web as alternative. Also "main" as default and using "switch"/"restore". Preview:
    - https://coderefinery.github.io/git-intro/basics/
    - https://coderefinery.github.io/git-intro/archaeology/
  - Email after day 2 https://coderefinery.github.io/2023-03-21-workshop/communication/#2023-03-22-summary-day-2-and-day-3-preparation
- MOOCify CodeRefinery
  - Agree on "taskforce"/planning date
    - Use team meeting
- [In-person retreat](https://hackmd.io/@coderefinery/in-person-retreat-2024)
  - Agree on planning meeting date
    - Use team meeting
- Move team meeting to another time?
  - Poll after the workshop
- Bring your own code -sessions 2nd and 9th Oct after team meetings


## 2023-09-11

- Can we offer "bring your own code" session(s) after the coderefinery workshop? the week later and/or few weeks later
  - to support learners with application of the learned stuff to their own code
  - RB: yes but please add to schedule and calendar
  - SW: can some people commit to this? eg 2. and 9.10 at 16 EEST , SW could host
    - RB: yes I have time to be there and help
  
- If you participate in the workshop in any role, please make sure you are listed at https://coderefinery.github.io/2023-09-19-workshop/

- Who will present the "welcome and introduction" and "concluding remarks" at workshop?
  - Richard

- Please help improving installation instructions
  - https://coderefinery.github.io/2023-09-19-workshop/
  - https://github.com/coderefinery/installation/issues
  - RB: thanks so much for issue reports but please also send pull requests. I will unfortunately not have any time this week to convert issues into PRs.

- How will the "open Zoom exercise room" work?
  - can we have the slide (which was presented in chat) in some source format?
  - can we add some information on https://coderefinery.github.io/2023-09-19-workshop/

- On-boarding sessions
  - https://coderefinery.github.io/2023-09-19-workshop/#schedule
  - Who will participate?
  - Sep 12 on-boarding: RB
  - Sep 12 install-help: RD
  - Sep 13 on-boarding: SW
  - Sep 13 install-help: RD

- List of exercises is up to date?
  - https://coderefinery.github.io/2023-09-19-workshop/exercises/
  - Please verify this for your sessions

- Do we have enough people to answer questions in document?

- If you want to get all links (zoom, collaborative document), the easiest thing is if you register, then you get them automatically

- This document is getting long and sluggish, where should we archive the older sessions?

- MOOCify CodeRefinery?
    - shorter sessions to do at own pace over longer time
    - modular lessons
    - team can focus more on support
    - certificates in the end
    - possible problems? -> commitment, interaction, ...
        - discussion could be on Zulip
    - CR taskforce to work on exploring the options?

- Summary for Mastodon
  - We had a busy meeting talking about the upcoming workshop + future. Onboarding tomorrow, and we are excited for the best workshop yet next week. There is still plenty of room for help of small and big sizes: https://coderefinery.github.io/2023-09-19-workshop/





## 2023-09-04

- install instructions (please simplify, please verify, please clarify)
  - https://coderefinery.github.io/installation/
  - MJ: There could be overall less explanation to make room for clear step-by-step instructions
- prepare zoom exercise setup
  - [Workshop Zoom Planning HackMD](https://hackmd.io/@coderefinery/ws-zoom-instructions)
    - See if you can edit the [Keynote in browser](https://www.icloud.com/keynote/029dhbpDDM3Min-NgpZTQWaRQ#CR_WS_ZOOM_Instructions)
  - SR pointed out that there should be someone in the Zoom to oversee that Code of Conduct is followed
    - Can we somehow state that this is the CoC and ask them to report?
- read and update onboarding manuals
  - These? https://coderefinery.github.io/manuals/
- furher disseminate the workshop. repost the linkedin [event](https://www.linkedin.com/events/coderefineryworkshopseptember197097925251006644224/comments/)

## 2023-08-28

- Online "writing retreat" retrospective
  - what was good and to keep? what to change for next time?
  - it is not easy to free up time
  - but it can help to know that others have somehow time at the same time
  - more regular check-ins
- In-person "Future and Writing" retreat
  - https://hackmd.io/@coderefinery/in-person-retreat-2024
  - steering group might want to participate in part of it
  - January or February? autumn is filling up and RB does not have a "free week" left
      - is zulip poll enough?  what dates to offer?
      - 15.jan, 22.jan, 29.jan, 5.feb
  - Help needed: mainly pre-schedule decision making like getting the dates and location.
    - Transportation
    - Coordination 
    - Schedule during the event
  - Places around Tromso:
    - https://en.uit.no/infrastruktur/enhet?p_document_id=675269
    - http://www.haraldvollen.no/
  - Places around Helsinki:
    - Kavalahti, https://partiokampat.fi/kavalahti/, photos: https://papa.kuvat.fi/kuvat/TOIMINTA/Partiok%C3%A4mp%C3%A4t/Kavalahti/
- Lesson development
  - "main" branch is default
  - use "git switch" and "git restore" instead of "git checkout"
      - are installation instrcutinos updated with the minimum version that has these?
        - no
  - git-intro motivation reworked
  - testing lesson reworked
  - git-intro: will probably offer a command-line track (default) and a web track (optional)
  - modular code development: more focus on command-line interface creation
  - Jupyter-lesson on the works -MJ
- Workshop
  - 130 registrants
    - Please advertise all!
    - Channels stats from last time: https://github.com/coderefinery/workshop-stats/tree/main/2023-Mar/plots
  - Workshop preparation most pressing tasks
    - update detailed schedules
    - please go through https://coderefinery.github.io/installation/
    - install instructions are clear and work? will they be clear if somebody only wants to attend 1 session?
    - zoom exercise setup: short document/page/infographics that explains how to join our central zoom either as exercise leader or as learner or as expert helper
      - MJ
    - reserve time for on-boarding and install help (it should be in your calendar)
- Citable lessons
  - we have one: https://zenodo.org/record/8280235
  - next steps: automation and other lessons (see chat for more info)
    - Link to chat? -> "lessons" -> "citable lessons"


## 2023-08-21

- Steering group meeting tomorrow
  - NeIC funding after 2023
  - towards non-profit organization
    - How to get organisations to donate workhours? What do they get?
      - Training for staff: more effective coding workflows, training for trainers
      - Visibility?
      - "we understand your needs better than other commercial companies"
      - freemium model: basic training is free and hackathons and on-demand can cost
- Workshop preparation steps:
  - How-to join video editing (RB)
  - Draft communication
    - Templates link: last workshop is probably the best starting point
  - Draft a plan/infographics/page for self-organized Zoom
  - Detailed schedule
  - Install instructions
  - Adjust [manuals for onboarding](): we have this time a session for video leaders and in-person leaders
- Lesson development: Wed-Fri 
  - The Idea: Choose a lesson, go through, create issues, fix issues
    - How about also practicing the lessons?
  - MJ: A thought: can we make the lesson format to be more like "short introduction and opening discussion, all info on topic, then demo or exercises or discussion" with clear separation/transition in between (RD: +1)
    - This could result to short (10-20min) videos (cut from the recording) and later on the workshop moves towards practical doing
      - I know we have been trying to do it earlier. My feeling is that this strictier structure would give the result more production value.
- Streamlining idea: instead of workshop..
  - We could do videos + regular Q&A sessions
    - Many benefits: please list here
      - Much easier to organise those smaller Q&A's or miniworkshops that have each time a certain topic
      - More streamlined work
    - Some possible drawbacks:
      - People join live stuff for the ambience
      - There's also something in joining an event
- Toot :elephant: 
  - Lesson development retreat happens this week. 
  - In the weekly team meeting the discussion went on to different possibilities in sharing knowledge. Would you rather participate in 2-week workshop or watch short videos and attend a monthly Q&A-session? Share your thoughts now, or join the workshop (https://coderefinery.github.io/2023-09-19-workshop/) and let us know afterwards.


## 2023-08-14

- Advertise September workshop.
    - Update your status [here](https://hackmd.io/-DpjUSRDTiyhRVoSCR0rvw?edithttps://hackmd.io/-DpjUSRDTiyhRVoSCR0rvw?edit)
    - Dhanya will follow up 
- Mark which lessons you want to 
  - [September Workshop planning HackMD](https://hackmd.io/@coderefinery/2023-Sep-ws-planning)
  - RB is reaching out to instructors about lessons; not worried that we will fill the slots
- Summary Mastodon Toot: The September CodeRefinery workshop is 5 weeks away (minus onboarding 1 week before). We are starting to share lessons to the teachers. Everyone can already register at: https://coderefinery.github.io/2023-09-19-workshop/ 

## 2023-08-07

- Online writing retreat:
   - somehow all the votes reset on zulip? there is only one vote now
   - dates: Aug 23-25
   - RB will add to CR calendar
- Video on how to join workshop: RB has a raw recording of two takes but needs to cut it
  - MJ can edit
- SC workshop abstract deadline Aug 11: RB working on it, SW can help (where do we work on this? -> https://github.com/coderefinery/reports-and-proposals/blob/sc_workshop/sc23-proposal/workshop/abstract.md)
- "CodeRefinery in 1 h" - draft will be shared soon
- Citable lesson: Samantha working on it (this week something may happen, no time so far)
- **Workshop**
  - 33 registrations currently for Sept workshop
  - HackMD containing June WS planning meet notes https://hackmd.io/@coderefinery/2023-september-workshop-planning-meet-2023-06-16
  - [Official planning HackMD](https://hackmd.io/@coderefinery/2023-Sep-ws-planning)
- Newsletter archive: https://tinyletter.com/coderefinery/archive
- Carpentries lesson template test: not forgotten but waiting for email answer; RB is on it; same as meeting with Carpentries, postponed to end of September/October (after another internal meeting, SW can organize)
- Idea: create short videos on smaller topics realted to Git etc.
  - Planning hackmd: https://hackmd.io/@coderefinery/cr-videos
- Summary Mastodon toot: Our writing retreat to update lesson content will happen Aug 23-25. Looking forward for the lesson development happening there. Also stay tuned for an upcoming video on how to join CodeRefinery Workshop and a 1 hour summary lesson explaining CodeRefinery 
 



## 2023-07-31

- Online writing retreat: decide about dates
  - currently Aug 23-25 looks best but only 2 votes so far
- RB working on "CodeRefinery in 1 hour" talk
  - part of PDC summer school
  - including 3x30 min exercises: git/github, cmake, containers
- We are invited to send an abstract to https://us-rse.org/rse-hpc-2023/
  - we can condense the RSEcon/SC abstracts to a lightning talk
- We are invited to contribute a paper about CodeRefinery
  - > Based on your presentation entitled “CodeRefinery: What We Learned from Teaching Software Engineering Practices to Students and Researchers in Nordics and Beyond” in SIAM CSE23, we wanted to invite you to consider writing a paper as an article for the Software Engineering Department in the Computing in Science & Engineering magazine, published by IEEE, which we edit. The Software Engineering Department accepts both peer-reviewed and editorial content. We are happy to discuss the options with you to choose the one that best fits your needs.  If you are interested, please contact us with your idea so we can help make sure it is a good fit. In addition, if you have other ideas or topics that you would like to write about, we are interested in discussing those with you. You can find more details about the Department here: https://www.computer.org/digital-library/magazines/cs/track-calls-for-papers#Software%20Engineering
  - we are looking for people who would like to be co-author
      - SW interested
      - MJ interested in greating figures
  - Articles for this track should not exceed 6,000 words, including all main body, bibliography, biography, and table text. Each table and figure counts for 250 words.
  - Motivation: one could finally cite us, currently we can only point to the project URL
- Citable lessons
  - adding CITATION.cff to all lessons is the first step (everything else is either easy or not so important) 


### Mastodon summary toots

We will now try something new: concluding each of our weekly team calls with a short summary on Mastodon (coming up in next toot).

This way the community can stay informed and another bonus is that it encourages us to reach a conclusion that is short to read and easy to communicate to those who were not at the meeting.



Team meeting summary 2023-07-31

We are planning an online writing retreat for our lesson content for end of August. The retreat gives an opportunity to develop material together. To join, please find us on chat or subscribe to the calendar invite (https://coderefinery.org/calendars/).

Improved citability: Our goal is to make it possible to cite individual lessons.

Working on conference presentations (RSECon'23 confirmed, SC'23 WIP) and starting a manuscript towards a paper about CodeRefinery.



## 2023-07-24

- Online "writing retreat"
  - 2-3 days which we can block in calendar to focus on writing/creating/updating lesson content
  - poll: see chat
- Registration for workshop is open: https://coderefinery.github.io/2023-09-19-workshop/
- Website got a number of updates: https://coderefinery.org/ - more to come, see issues
- If you want to help out, https://coderefinery.org/tasks/ is currently the best way to find out what needs help
- CR inspired project https://www.cecam.org/workshop-details/1260
    - www.cecam.org is a good place to advertice to get exposure for EU grants 


## 2023-07-10
- Schedule update seems good
- Online writing retreat
  - Aug, to be scheduled 
- In-person writing retreat
  - Oct 16-20 seems a good fit
  - Oct 23-27 collides with Nordic-RSE unconference
  - We can try around Aug 22-23


## 2023-07-03

- Sep workshop
  - we will go for a hybrid model: keep two weeks but add more air/space in second week to lessons and inbetween lessons and make lessons more relateable 
- TODO list
  - create a page where it is clear how people can help
- August 22-23 meeting
  - we will drop this but RB needs to communicate this to all affected


