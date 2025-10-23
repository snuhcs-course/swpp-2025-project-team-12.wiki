# 2025.10.23

**[Meeting]**

Goal: Ensure the app runs smoothly and looks polished before the midterm presentation.

Backtesting: Begin verifying the performance of the recommendation algorithm (backtesting) as soon as possible, but it will not be included in the midterm presentation due to time constraints.

To-do list:
* Implement the recommendation feature using Retrofit
* Unify the design of the detailed page graphs
* Resolve the login token issue

**[TA Meeting]**

Topic: Q&A on Frontend Testing

Q: It’s difficult to determine what exactly should be tested on the frontend.
→ Focus testing on the ViewModel. In other words, test only function-based logic; data structures like DTOs do not need to be tested.
Also, low test coverage will not result in any penalties, so no need to worry too much about it.

Q: If a function includes a DTO, will the DTO also be counted in the coverage?
→ Needs to be checked

Feedback:

The schedule currently lacks clear deadlines → Be sure to specify them in future timelines.

Testing and coverage results must be completed before the next TA meeting.

[Considerations Before Midterm Presentation]

Clear mapping between user cases and features enhances persuasiveness.
In particular, the stock recommendation explanation section and index-based situation description are key, but the current UI’s explanation area is too small → requires improvement.

Additional Considerations:

There is some doubt about the feasibility of generating successful stock recommendations purely through prompting. If it were truly effective, many people would already be wealthy using this method — suggesting a need to reflect on the limitations of this approach and potential ways to improve it.

**[Backend Meeting]**
1. split BE testing tasks
2. add Recommendatiaon approproateness checking implementation task.
3. Hold 'Connection test between server and DB' / 'Connect FE with BE' tasks

# 2025.10.16
1. UI theme: Google Material Design 3 (1.13.0)

# 2025.10.02
1. Handle pull request of team exercise today : PM (Hyeongseo Youn)
2. Update design document by this saturday(10-04)
    - update implementation details of back-end part : BE team should update their own work
3. Update Requirements & Specifications document by this saturday(10-04)
    - update project abstract : Minkyun Seo
    - update customers : Minkyun Seo
    - research and update competitive landscape : Minkyun Seo
    - research, create, and update user cases, stories, and acceptance criteria : Chanwoo Kim, Jaemin Shim
    - update non-functional requirements : Donghun Lee
    - update user interface requirements with figma : Seunghyun Lee
4. Organize(Create new/merge) branch needed and make demo for iteration1 by this saturday(10-04) : Seunghyun Lee

# 2025.09.25
1. Divide back-end and front-end team
    - FE team : Seunghyun Lee, Hyeongseo Youn
    - BE team : Chanwoo Kim, Donghoon Lee, Jaemin Shim, Minkyun Seo