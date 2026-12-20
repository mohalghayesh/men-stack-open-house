# Open House – Instructor Guide

Use the latest auth template (routes without hyphens: /auth/signup, /auth/signin, /auth/signout). Check the template repository link in Setup before delivery. Students may use MongoDB locally (recommended if Atlas is blocked). Test the current template first.

1. Set up, demo the CSS principles, and style the auth pages together.
2. Give students the multipart CRUD activity (sections 1–6). Encourage them to work from requirements first and use solution dropdowns only to check or unblock. Each task has a test checkpoint. The initial activity is practice, not a new ownership lesson.
3. Demonstrate the difference between a user document, an ObjectId, and a populated reference. Create a new listing after adding ownership; older records may lack an owner.
4. Test authorization with two separate accounts, including direct GET Edit and unauthorized PUT/DELETE requests.
5. Code along on favorites, then demonstrate the array in Compass and the updated ERD. Show why the favorite user ID must come from the session.
6. Explain embedding vs referencing before building questions. Open Compass and compare the nested question with its author ID.
7. Format BHD prices and do a final end-to-end check.

The lesson deliberately keeps familiar controller functions and explicit data objects. It does not introduce image upload, AI helpers, or mapping APIs. The included sample photos are illustrative stock imagery; addresses are fictional. The project is a classroom app, not a production-ready deployment; production would need additional auth/session, CSRF, abuse/validation, and operational hardening.
