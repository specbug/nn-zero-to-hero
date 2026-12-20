# Housekeeping rules for this repo

The owner writes every notebook and note, and saves notebooks here from Colab. Claude handles structure, the README and pull requests.

## Never

- Never change the content of a notebook or note: no reformatting, no clearing outputs, no typo fixes, no re-serialising the JSON.
- Never move, rename or delete a notebook the owner saved without asking first. Moving one breaks the Open in Colab badge that Colab puts in it, and the owner's next save from Colab recreates it at the old path.
- Never push to `main`. Push to the session's working branch and open a pull request; the owner merges. (The owner may save from Colab straight to `main`; that is their call.)
- Never put a Drive or Colab link to the owner's working copy in the repo. The repo is public; those links are for chat only.
- Never schedule check-ins, reminders or polling (no `send_later`, scheduled tasks or loops), including the PR "safety-net" check-ins. Act only when the owner writes or a GitHub event arrives.

## Layout

- One top-level folder per lecture, numbered in course order:
  `01-micrograd`, `02-makemore`, `03-makemore-mlp`, `04-makemore-batchnorm`, `05-makemore-backprop-ninja`, `06-makemore-wavenet`, `07-gpt`, `08-gpt-tokenizer`, `09-gpt2-reproduction`.
- A notebook's file name is whatever the owner saved it as (lecture 1 is `01-micrograd/01_micrograd.ipynb`). Only one copy of each notebook lives in the repo.
- The README is the intro line and the Lectures table, nothing else: no process explanations, disclaimers or sections about how the repo is maintained.
- Each lecture's row in the README's Lectures table has the folder link, an Open in Colab link for each of its notebooks on `main` (`https://colab.research.google.com/github/specbug/nn-zero-to-hero/blob/main/<path>`, shown as `[Lecture](…) · [Exercises](…)`), and a Status: `In progress` once the owner starts it, `Done` when they say it is finished.

## After the owner saves from Colab

Colab's **File → Save a copy in GitHub** makes a commit titled "Created using Colab" on the branch the owner picks.

1. Fetch and look at what the save added.
2. If the notebook landed outside its lecture folder, or an older copy of it exists elsewhere, tell the owner and propose the cleanup. Don't do it unasked.
3. Bring the README row up to date (folder, notebook link, status).
4. Commit and open a PR. Each lecture gets its own PR; housekeeping that is not about one lecture goes in a PR of its own.

Branches: Colab can only save to a branch that already exists. When the owner wants a lecture reviewed as a PR, push a branch for it first so they can pick it in Colab's save dialog. After a PR is squash-merged its branch is deleted; start the next one from the latest `main`.

Tips to give the owner about Colab's save dialog:
- Set the file path to the lecture folder, e.g. `02-makemore/02_makemore.ipynb`.
- "Include a link to Colaboratory" adds a badge cell pointing at the branch and path saved to. Saved to a lecture branch, that link breaks once the branch is deleted after merge. Unticking it avoids that; the README already links to every notebook.

## Reading a notebook (reviews)

- What's on GitHub: `git show <ref>:<path>`.
- The owner's latest unsaved-to-GitHub work: the Google Drive folder titled `nn-zero-to-hero` in the owner's My Drive. Find it with the Google Drive connector (`search_files`: `title = 'nn-zero-to-hero' and mimeType = 'application/vnd.google-apps.folder'`), list it (`parentId = '<folder id>' and trashed = false`), and `download_file_content` the notebook. The bytes are saved to a file under the session's `tool-results` directory. Colab autosaves to Drive every few minutes.

## New notebooks

When the owner starts a lecture and asks for a notebook, create it in that Drive folder with `create_file`: title `NN-topic.ipynb`, `contentMimeType` `application/vnd.google.colaboratory`, `disableConversionToGoogleType` true, and the content of a blank nbformat-4 notebook with one empty code cell. Give the owner the returned Colab link (`viewUrl`) in chat.
