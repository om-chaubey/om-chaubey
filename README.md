![Om Chaubey | Computer Science and Engineering](assets/om-chaubey.svg)

I’m Om, a computer science student at GL Bajaj in Mathura. I build Python backends and web apps. In my latest project, I worked with classmates on a way for students to ask a tutor for help while keeping personal details out of their questions.

## Featured project · ChildSafe-X

ChildSafe-X is a school tutoring prototype I built with my college team. Teachers choose the reading material. Students can preview a question, see which personal details the app detected, and decide what to send.

[Explore the source code](https://github.com/om-chaubey/ChildSafe-X) · [Follow the textbook demo](https://github.com/om-chaubey/ChildSafe-X/blob/main/TEXTBOOK_DEMO.md)

**A moment from the offline demo**

A student asks *“How do plants make food?”* and includes an account number in the same message. ChildSafe-X masks the number, finds the passage about photosynthesis in the teacher’s chapter, and gives the student a link to page 2 so they can check the explanation themselves.

![ChildSafe-X shows the photosynthesis passage, a link to page 2, and the student's question with the account number masked.](assets/childsafe-x-textbook.png)

<details>
<summary><strong>How we built it</strong></summary>

- **Privacy preview.** Python rules flag details such as roll numbers and selected Hindi or Hinglish disclosures. Students can review the masked wording before submitting it.
- **Textbook search.** The FastAPI app searches the uploaded PDF on the teacher’s computer and returns passages with page references. The demo above runs offline.
- **Teacher controls.** Teachers can set learning policies and compare how two settings respond to the same fictional question. SQLite stores the classroom settings.

</details>

The v1.3 release passed 129 automated tests. They cover cases such as masking a roll number, restricting lesson edits to teachers, and returning the right PDF page. [Read the tests](https://github.com/om-chaubey/ChildSafe-X/tree/main/backend/tests)

## More of my work

- **Autonomous Task-Planning Agent** breaks a goal into steps, tracks what each tool did, and revises the plan when a step fails.
- **Research & Workflow Assistant** uses a planner to split up research questions and a review step to send incomplete answers back for another pass.

I’m open to software engineering internships. [Connect on LinkedIn](https://www.linkedin.com/in/om-chaubey-98a59b232) · [Browse my public repositories](https://github.com/om-chaubey?tab=repositories)
