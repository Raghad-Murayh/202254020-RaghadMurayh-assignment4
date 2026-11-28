# AI Usage Report

## AI Tool Used

I used ChatGPT (GPT-5.6 Sol) while developing Assignment 4.

## Usage Log

| ID | Tool (Model) | Date | Purpose | Files Affected | What I Changed and How I Verified It |
| --- | --- | --- | --- | --- | --- |
| C01 | ChatGPT (GPT-5.6 Sol) | 2026-11-28 | Help with final code cleanup, API error handling, Back to Top navigation, deployment, and documentation for Assignment 4. | `index.html`, `styles.css`, `script.js`, `README.md`, `docs/technical-documentation.md` | I reviewed the AI suggestions before using them and kept the changes simple and consistent with my existing portfolio. I tested the website locally and after deploying it with GitHub Pages. |

## How I Used AI

I used ChatGPT to help me clean and finalize my Assignment 3 portfolio for Assignment 4.

### Code Cleanup

I provided my existing HTML, CSS, and JavaScript files to ChatGPT and asked for help reviewing them for code quality.

ChatGPT helped identify inconsistent spacing, comments, and a CSS selector typo. I reviewed the suggested changes and kept the existing website design and functionality.

I also made the Filter and Sort dropdown styling consistent.

### API Error Handling

ChatGPT suggested checking the HTTP response before processing the data returned by the external date API.

I added a response check so that unsuccessful requests are handled by the existing error feedback.

While testing the deployed website, I also encountered a CORS problem with the date API. ChatGPT helped me understand the error and replace the API provider while keeping the same current-date feature.

I tested the updated API locally and on the deployed website.

### Back to Top

I did a Back to Top link because it was useful for navigation.

The feature uses the smooth-scrolling behavior that already existed in the website.

### Deployment

ChatGPT guided me through deploying the portfolio using GitHub Pages.
After deployment, I tested the public website and its main features.

## Changes I Made to AI Suggestions

I reviewed the AI-generated suggestions before implementing them. The main decisions and changes I made were:

- Kept the existing portfolio design instead of redesigning the website.
- Kept the code simple and similar to my existing coding style.
- Kept the current-date feature while replacing the API provider after encountering a CORS issue.
- Used only the cleanup changes that were relevant to my existing code.

## Benefits and Challenges

### Benefits

AI helped me review the existing code and identify small issues that were easy to overlook.

It also helped me understand the CORS error that occurred when testing the external API after deployment.

AI guidance made it easier to deploy the website and verify the final portfolio.

### Challenges

One challenge was deciding which AI suggestions were necessary without making the existing project more complicated.

Another challenge was troubleshooting the external API when it worked during some tests but failed after the website was deployed.

I had to test the suggested changes and make sure they worked with my existing portfolio instead of using them without verification.

## Learning Outcomes

Through this assignment, I learned more about reviewing and cleaning existing HTML, CSS, and JavaScript instead of only adding new features.

I learned how HTTP response checking improves API error handling and how CORS can affect external API requests from a deployed website.

I also learned how to deploy a static website publicly using GitHub Pages.

## Responsible Use and Modifications

I reviewed the AI-generated suggestions before adding them to my project.

I kept the implementation simple.

I tested the changes locally and on the deployed website and did not rely on AI suggestions without checking that they worked with my existing project.

## Testing and Verification

I tested the final portfolio by:

- Testing the light and dark mode.
- Refreshing the page to verify that the selected theme was remembered.
- Testing project filtering and sorting.
- Testing the contact form validation and feedback.
- Testing the external date API.
- Testing the Back to Top link.
- Resizing the browser window to verify the responsive layout.
- Testing the publicly deployed website.

## AI Usage Declaration

**Name:** Raghad Murayh  
**Student ID:** 202254020  
**Date:** 2026-11-28

> I declare that this report and the attached evidence document all of my AI use in this assignment, with complete and unedited conversations, and that I understand and can explain all the code I submitted. I understand that undeclared AI use or a false declaration will be treated as plagiarism according to KFUPM regulations.