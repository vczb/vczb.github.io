# Gemini Image Generation

## Choose Gemini for the job

- Use Gemini Nano Banana for photorealistic scenes, people, food and images where rendered text must read correctly, such as a headline or a short call to action.

- Prefer local composition for exact brand layouts, logo placement, templates and series that must stay consistent from post to post.

- Combine both routes when it helps. Generate the hero photo in Gemini, then add the logo, headline and brand framing locally.

- Expect brand drift and small extra text from Gemini even when the prompt forbids them. Check colors and every visible word before showing the result as usable.

## Write the prompt

- State the aspect ratio first, such as square 1:1 for an Instagram feed post, and set the same ratio in the Gemini image tool when it offers one.

- Describe the subject, setting, brand colors and style in concrete terms. Name the exact headline text and button text in quotes and ask for no other text and no other brand logos.

- Keep rendered text short. A headline plus one short pill or button renders far more reliably than paragraphs.

- Carry the full prompt, the aspect ratio and the save destination into the `browser.browse` task, since the browser cannot see the conversation.

## Generate in Gemini

- Open Gemini through `browser.browse` and confirm the user is signed in before generating. Stop and report when sign-in is still needed instead of entering credentials.

- Use the Create image tool, shown as Nano Banana, and wait for generation to finish before judging the result.

- Report what Gemini actually produced, including any text errors, extra text or style drift from the prompt.

- Treat a share link as public to anyone who holds it. Create one only for retrieval or when the user asks, and never publish the image anywhere without the user's approval of the exact image.

## Retrieve the file through the share link

- Do not rely on the Download button inside Gemini. It can show a downloaded confirmation while the browser captures no file.

- Create or open the Gemini share link for the generated image. The share page shows the image without the prompt or conversation and needs no sign-in to view.

- Click Expand image on the share page and read the direct image URL, which is an lh3.google.com or lh3.googleusercontent.com address.

- Fetch that direct URL promptly with `muse.exec` and save it under the workspace folder for the project, because Google image URLs of this form may expire. The share route verified in practice returned a 1024 by 1024 rendition, which suits Instagram but not print.

- Verify the saved file before presenting it. Open it with `muse.read`, confirm the format and dimensions, and read every visible word for errors.

- Fall back to a cropped screenshot only when the direct URL route fails, and say plainly that the result is a screenshot crop rather than the original file.

## Present and publish

- Show the saved image to the user with its file attached in the reply, and name any deviations from the prompt in plain language.

- Wait for the user's approval of the exact image before posting it, adding it to a profile or using it in a scheduled series.

- Save the prompt and the Gemini chat or share link beside the project files when the image may need a revision, so the same generation can be reopened and restyled.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Google Gemini](https://gemini.google.com/app) for Nano Banana image generation in the user's signed in account. Carry the full prompt and aspect ratio into the browser task and verify the rendered text there.

## Alternatives for better results

- Ask Gemini to restyle its own generation when the scene is right but the colors drift, instead of starting from a new prompt and losing the composition.

- Generate two variants only when the first misses on text or brand, since each generation spends the user's account allowance.
