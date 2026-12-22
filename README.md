# DCIT323 Lab 6: HTML Essentials

The full instructions are in [instructions.md](instructions.md). Start with Setup. Fill in every section below before the deadline, and keep these headings and the `Name:` and `Student ID:` labels as they are.

## Student

Name: Emmanuel Cobbinah

Student ID: 22311135

## What works

- Four linked pages (index.html, tasks.html, add-task.html, about.html) that share the same skip link, header, navigation and footer.
- The home page has one h1, the in-page link to the plan article, and the Related aside.
- The tasks page has a table with a caption, header cells with scope, and time elements for the due dates.
- The Add task form has a label for every field and browser validation for the required fields, course code, hours and email.
- The about page has my photo, the chart figure with a caption, the divider, the course list, the glossary and an embedded video.
- The HTML passes `npm run check` and the W3C validator on index.html.

## Where I stopped

I completed all four required HTML pages and the accessibility checks. The remaining Lighthouse warning about touch-target spacing will be addressed in Lab 7.

## Accessibility checks

![Lighthouse accessibility score for index.html](images/lighthouse-index.png)

Lighthouse accessibility scores (mobile): index.html 95, tasks.html 95, add-task.html 96, about.html 96. Each page shows the same warning that touch targets need more spacing, which needs CSS and will be fixed in Lab 7.

Keyboard check: I tabbed through every page, the skip link moved focus to main, and I could reach and submit the form with the keyboard.

## Bonus: Video with captions

Leave this empty if you did not do the bonus. Otherwise: one sentence on what your video shows.

## Reflection

Page 1: ![Reflection page 1](reflection/page1.jpg)

Page 2: ![Reflection page 2](reflection/page2.jpg)

## Help and tools used

- Visual Studio Code – writing and editing HTML.
- Chrome browser and Lighthouse – testing accessibility.
- W3C HTML Validator – checking HTML errors.
- Claude – understanding HTML concepts and reviewing code.

## Plagiarism pledge

I affirm that all work submitted for this course, including assignments, designs and code, is entirely my own. Any external materials, such as images, videos, templates, libraries, or code snippets, will be properly cited. I understand that plagiarism or unauthorised collaboration constitutes academic misconduct and may lead to the failure of the course and further disciplinary action.

Name and date: Emmanuel Cobbinah, 15th December 2026
