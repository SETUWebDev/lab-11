# Lab Sheet 11: Forms and JavaScript

The last lab brings together forms (Section 10) and JavaScript (Sections 11 and 12): events that make a form interactive, validation with your own messages, and building the page from what users enter.

Each exercise has a page (E1.html) that loads a script (E1.js) with defer. Write your code in the .js file and test it on the page in Chrome, with the console open (F12). Hand in by committing and pushing to this repository.

The full brief, with live previews and automatic checks for every exercise, is in **Lab 11** on the course site (Section 12).

> **Due date to be confirmed.**
>
> **Comments (header and body) should be included in all files.**
>
> **Declare any AI use: an AI: line in every commit message, and AI-DISCLOSURE.md filled in (see Using AI).**

## Your progress

Tick each one off as you commit it (edit this README on github.com, or in VS Code).

- [ ] Exercise 1: Interactive sign-up form (`E1.html`, `E1.css`, `E1.js`)
- [ ] Exercise 2: Validation with JavaScript (`E2.html`, `E2.css`, `E2.js`)
- [ ] Exercise 3: A feedback wall (`E3.html`, `E3.css`, `E3.js`)
- [ ] Extension 4: Your own contact form (the `E4` folder)
- [ ] `AI-DISCLOSURE.md` filled in, and an `AI:` line in every commit message

## Exercise 1: Interactive sign-up form

Event handling: click, input and change. Work in E1.js; E1.html already has the form.

- [ ] Show/hide password: clicking #toggle switches #pw between type="password" and type="text". The button says Show or Hide, and its aria-pressed is "true" while the password is showing.
- [ ] Character counter: as the bio is typed (the input event), #left shows how many of the 120 characters are left: 115 characters left. Add the class warn when fewer than 20 are left, and remove it otherwise.
- [ ] Agree to join: #join starts disabled. When #terms changes (the change event), enable #join only when the box is ticked.

**Commit as:** `E1.js`

## Exercise 2: Validation with JavaScript

Check a form with JavaScript and show your own messages. Work in E2.js. The form has novalidate, so the browser leaves the checking to you; each field already has an error paragraph linked with aria-describedby.

- [ ] On submit, call event.preventDefault() and check every field:

- Name: at least 2 characters (after trim). Message: Enter your full name
- Student number: C followed by 8 digits, checked with a regular expression and .test(). Message: Student numbers are C followed by 8 digits
- Email: ends in @setu.ie. Message: Use your @setu.ie email
- Year: chosen. Message: Choose your year

- [ ] For a field that fails: put its message in its error paragraph, add the class invalid, and set aria-invalid="true". For a field that passes: clear its message, remove the class, and set aria-invalid="false". Write one function that does this, and call it for every field.
- [ ] When everything passes, show Thanks, Aoife! You're registered. in #status (the first name only), and reset the form.

**Commit as:** `E2.js`

## Exercise 3: A feedback wall

Interaction: building the page from what users enter. Work in E3.js.

- [ ] Star rating: clicking a star sets the rating, and gives that star and every star before it the class on (and no others). Use one listener on #stars, event.target.closest(".star") and dataset.value (event delegation).
- [ ] On submit, call preventDefault. With no rating, show Choose a rating in #msg. Otherwise create an li with a span.stars holding one ★ per star ("★".repeat(rating)), a p with the comment, and a button with the class delete and the text Delete. Use textContent, never innerHTML: the comment comes from a user. Put it at the start of #wall (prepend).
- [ ] After posting: update #total, clear the comment and #msg, and reset the stars.
- [ ] Delete: one listener on #wall that removes the li whose Delete button was clicked, and updates #total.

**Commit as:** `E3.js`

## Extension 4: Your own contact form

Make the contact form on your Introduce yourself site interactive (the one from Lab 9's extension; add one if you haven't).

- [ ] Copy your site into the E4 folder of this repository, with a script.js linked with defer from every page.
- [ ] Validate the contact form with JavaScript: novalidate on the form, your own message for each field in an error paragraph linked with aria-describedby, the class invalid and aria-invalid on fields that fail, and a regular expression for at least one field.
- [ ] Add a live character counter to the message box, with a warning style near the limit.
- [ ] When the form passes, show a thank-you message with the person's name instead of sending it, and reset the form.
- [ ] Add one more interactive feature using event delegation or createElement, such as a dark-mode button or a menu that opens and closes. Test with the keyboard only, with no console errors, and comment every block of code.

**Commit in:** the `E4` folder

## Handing it in: commit and push

There's no saving to a share drive. **Your work is handed in when you push it to this repository.** Whatever is here at the deadline is what gets marked.

1. **Accept the invitation** from GitHub (check your email) so you can push to this repository.
2. **Clone** it to your computer:
   - **VS Code:** *Source Control* → *Clone Repository* → paste this repository's address.
   - **GitHub Desktop:** *File* → *Clone repository*.
   - **Command line:** `git clone <this repository's address>`
3. Work in the cloned folder: edit the starter files that are already here (`E1.html`, `E1.css` …). Open each exercise's page (E1.html) in **Chrome** and press F12 to see the console. The same exercises are on the course site, with live previews and automatic checks: copy your finished code back into these files.
4. **Commit** each time you finish an exercise, with a short message saying what you did, e.g. "Finish exercise 2", and a last line saying whether you used AI (see *Using AI* below). Little and often is best: your commit history shows how you built your work.
5. **Push** your commits to GitHub. Check on github.com that your latest work is there.

Commits pushed after the deadline aren't marked.

## Using AI

AI is allowed in this module, but you must declare it, **as you go** and **at the end**. Together they keep a history of how you worked.

- **Every commit message ends with a line starting `AI:`** that says whether and how you used AI for that work:

  ```
  Finish exercise 2

  AI: ChatGPT explained :nth-child; I wrote the selectors myself
  ```

  or simply `AI: none`. In **VS Code**, press Enter for a new line in the commit message box. In **GitHub Desktop**, put it in *Description*. On the **command line**: `git commit -m "Finish exercise 2" -m "AI: none"`.
- **Pasting in code from AI?** Commit it unchanged first (`AI: pasted from Copilot`), then commit your own changes, so the difference between the two commits shows exactly what you changed.
- **Before the deadline, fill in [`AI-DISCLOSURE.md`](AI-DISCLOSURE.md)**: whether you used AI, where, your prompts or share links, the code you got, how you changed it, and what you learned. Commit it with your work.

## Feedback

After marking, your mark and feedback appear in this repository as `FEEDBACK.md`.
