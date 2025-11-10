# 2025.11.06
## Decisions & Changes
*
*

# 2025.10.23

## [Meeting]

* **Goal:** Have the app look polished and work smoothly by the midterm presentation.
* **Backtesting:** Begin validating the recommendation algorithm’s performance (backtesting) as soon as possible, but exclude it from the midterm presentation due to time constraints.

**To-dos:**

* Implement the recommendation feature with **Retrofit**.
* Standardize the graph design on the detail page.
* Resolve issues related to the login token.

## [TA Meeting]

**Q&A on FE Testing**

* **Question:** It’s hard to know exactly what to test on the FE side.
  → **Answer:** Focus tests around the **ViewModel**. In other words, it’s sufficient to test logic in the form of functions; parts that only define data structures (like **DTOs**) don’t need tests. Don’t worry too much if test **coverage** is low—there’s no penalty for that.

* **Question:** If a function that includes a DTO is tested, is the DTO also counted toward coverage?
  → **Answer:** Needs to be verified directly.

**Feedback:**

* The schedule lacks clear deadlines → Specify due dates in future plans.
* **Testing and coverage must be produced before the next TA meeting.**

**Considerations Before the Midterm Presentation**

* Clear mapping between user cases and features strengthens persuasiveness.
* The explanation section for stock recommendations and the context explanation using indices are key, but the current UI’s explanation area is too small → needs improvement.

**Additional Considerations**

* There is doubt about how realistic stock recommendations are with prompting alone. If it were truly effective, many would already be getting rich from it; therefore, reflect on the approach’s limitations and possible directions for improvement.

## [Backend Meeting]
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