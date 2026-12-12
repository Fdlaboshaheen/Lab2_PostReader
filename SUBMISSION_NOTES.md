# Lab 2 – what to submit on Moodle ("מעבדה 2", due 12 Dec 2026, 23:59)

**Git repository:** https://github.com/Fdlaboshaheen/Lab2_PostReader

**Screenshots** (folder `screenshots/`):
1. `1_loading_spinner.png` – the loading spinner
2. `2_post_list.png` – the post list
3. `3_created_post.png` – the "Created post #101" message

**AI assistant note (two sentences):**
I used an AI assistant (Claude) to generate the Post model, the ApiService (GET and POST) and the FutureBuilder screen from the lab instructions, and it got the JSON types and the nullable id right. I had to fix a lint warning (`(_, __)` → `(_, _)` in the separator builder), add a timeout to the POST request as well, and replace the default template test that no longer matched the app.
