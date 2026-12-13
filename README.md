# Little Wonders Academy website

A lightweight, responsive school website built with plain HTML, CSS, and JavaScript. It has no package install or build step, so it can be uploaded directly to GitHub and served from Vercel.

## Preview locally

Open `index.html` in a browser. The site uses no backend or build process.

## Deploy with GitHub and Vercel

1. Unzip this project and create a new GitHub repository.
2. Upload the project files so `index.html` is at the top level of the repository.
3. In Vercel, choose **New Project** and import that GitHub repository.
4. Select **Other** as the framework preset. This is a static HTML site, so leave the build command blank and use the repository root as the output directory.
5. Select **Deploy**. Later pushes to the connected GitHub repository will trigger new deployments.

## Update the site

- Replace the temporary text mark in `index.html` with the school logo when it is ready.
- The hero photo area is a designed placeholder. Replace its contents with a school photo when available.
- The gallery currently contains empty, pastel photo slots. Replace those slots with real school photos when available.
- The parent testimonial section is present but hidden until approved content is ready. Remove its `hidden` attribute and add real testimonials when ready.
- Add FAQ answers inside the matching empty `.faq-answer` elements in `index.html`.
- Update program names, ages, or descriptions in the program cards if the school's offerings change.
- School colors, layout, and responsive styles are in `styles.css`.

## Contact links

The phone, WhatsApp, email, and Instagram links are set to the details supplied for Little Wonders Academy. The campus map button opens a Google Maps search for the provided address.
