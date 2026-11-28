# Technical Documentation

## Project Structure

* `index.html`: Contains the structure and content of the portfolio website.

* `styles.css`: Contains the website design, responsive layout, light/dark mode styles, project filter and sorting styles, and transitions.

* `script.js`: Contains the JavaScript for theme persistence, project filtering, project sorting, contact form feedback, and external API integration.

* `assets/image/`: Contains the images used for the projects.

* `docs/`: Contains the AI usage report and technical documentation.

* `presentation/`: Contains Video Demo.

## Technologies Used

The portfolio website was developed using HTML, CSS, and JavaScript.

The browser's `localStorage` is used to save the user's light/dark theme preference.

An external API is used to retrieve and display the current date.

GitHub Pages is used to deploy the portfolio publicly.

## Main Features

* About Me, Projects, and Contact sections.

* Navigation links with smooth scrolling between sections.

* Two project cards with images and descriptions.

* Project filtering using a dropdown menu with All, Web Projects, and Database Projects options.

* Project sorting using A-Z and Z-A options.

* Light and dark mode with the selected theme saved using `localStorage`.

* External API integration to display the current date.

* Contact form with HTML validation and JavaScript success feedback.

* Responsive layout for desktop and mobile screen sizes.

* Back to Top link with smooth scrolling.

## Theme Preference

The light and dark mode feature uses JavaScript and `localStorage`.

When the user changes the theme, the selected value is saved as either `dark` or `light`. When the website is opened or refreshed, JavaScript reads the saved value and applies the correct theme.

## Project Filtering

Each project card has a `data-category` attribute that identifies its category.

The Hospital Appointment System is categorized as `database`, while the Student Assignment Planner is categorized as `web`.

The project filter is implemented using a dropdown menu. When the selected option changes, JavaScript compares the selected value with each project's category and displays only the matching projects.

Selecting All displays both projects.

## Project Sorting

A sorting dropdown allows users to arrange the project cards alphabetically using A-Z or Z-A.

JavaScript reads each project's title and changes the order of the project cards based on the selected sorting option. The sorting feature works together with the existing project filtering feature.

## External Date API

The website uses an external API to retrieve the current date for the `Asia/Riyadh` timezone.

JavaScript uses `fetch()` to retrieve the data. The response is checked before the data is processed, and the date is formatted in English and displayed in the navigation area.

If the API request fails, the website displays `Date unavailable`.

## Project Layout

The project-card layout is designed so that when filtering displays only one project, the card keeps approximately the same width as when both projects are displayed instead of expanding across the entire Projects section.

## Contact Form Feedback

The contact form uses HTML validation through `required` fields and the `email` input type.

JavaScript listens for a valid form submission and prevents the default form submission behavior because the website does not use a backend.

After a valid submission, a feedback message is displayed to confirm that the form was completed successfully.

## Back to Top

A Back to Top link is included near the bottom of the website.

The link uses the existing smooth scrolling behavior to return the user to the top of the page.

## Responsive Design

The website uses a CSS media query for screen widths of 700 pixels or less.

On smaller screens:

* The navigation changes to a vertical layout.
* Navigation links can wrap to fit the available space.
* Project cards change from a side-by-side layout to a vertical layout.
* Section spacing is reduced.
* The current date is hidden to keep the navigation from becoming crowded.

## Animations and Transitions

The website includes smooth scrolling when navigating between sections and when using the Back to Top link.

A CSS transition is also used to make the background and text color changes smoother when switching between light and dark mode.

Hover effects are used on navigation links, the contact form button, and the Back to Top link.

## Deployment

The portfolio is publicly deployed using GitHub Pages from the `main` branch of the Assignment 4 repository.

The deployed website can be accessed at:
https://raghad-murayh.github.io/202254020-RaghadMurayh-assignment4/


## Testing

The website was tested by:

* Switching between light and dark mode and refreshing the page to verify that the selected theme was saved.
* Testing All, Web Projects, and Database Projects to verify that project filtering worked correctly.
* Testing A-Z and Z-A project sorting.
* Testing project filtering and sorting together.
* Testing the external date API on the deployed website.
* Testing empty fields and invalid email input in the contact form.
* Submitting valid form information and verifying that the success feedback appeared.
* Testing the Back to Top link and smooth scrolling.
* Resizing the browser window to verify the responsive layout.
* Testing the navigation links.
* Testing the publicly deployed website using GitHub Pages.