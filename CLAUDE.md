# Housekeeping rules for this repo

The owner writes every notebook and note. Claude only handles structure, syncing and git.

## Never

- Never change the content of a notebook or note: no reformatting, no clearing outputs, no typo fixes, no re-serialising the JSON. Commit the bytes exactly as they come from Drive.
- Never push to `main`. Push to the session's working branch and open a pull request; the owner merges.
- Never put a Drive or Colab link to the owner's working copy in the repo. The repo is public; those links are for chat only.
- Never schedule check-ins, reminders or polling (no `send_later`, scheduled tasks or loops), including the PR "safety-net" check-ins. Act only when the owner writes or a GitHub event arrives.

## Layout

- One top-level folder per lecture, numbered in course order:
  `01-micrograd`, `02-makemore`, `03-makemore-mlp`, `04-makemore-batchnorm`, `05-makemore-backprop-ninja`, `06-makemore-wavenet`, `07-gpt`, `08-gpt-tokenizer`, `09-gpt2-reproduction`.
- A file keeps its Drive title as its filename and goes into the folder whose number matches its `NN-` prefix (`01-exercises.ipynb` goes to `01-micrograd/`).
- When a lecture folder first appears, fill in its row of the Lectures table in `README.md`: the folder link, an Open in Colab link to the notebook on `main` (`https://colab.research.google.com/github/specbug/nn-zero-to-hero/blob/main/<path>`), and Status `In progress`. Set Status to `Done` when the owner says the lecture is finished.

## Sync (when the owner says "sync")

The source is the Google Drive folder titled `nn-zero-to-hero` in the owner's My Drive. The owner edits those notebooks in Colab.

1. With the Google Drive connector, find the folder (`search_files`: `title = 'nn-zero-to-hero' and mimeType = 'application/vnd.google-apps.folder'`), then list it (`parentId = '<folder id>' and trashed = false`).
2. For each `NN-*.ipynb`, call `download_file_content`. The bytes are saved to a file under the session's `tool-results` directory. `cp` that file to `NN-topic/<title>`. Never open and re-save it.
3. Check that it parses: `python3 -c "import json,sys; json.load(open(sys.argv[1]))" <path>`. If it doesn't, stop and tell the owner.
4. If `git status` shows no change, say so and stop.
5. Commit (`Sync 01-micrograd from Colab`) and push. Each lecture gets its own PR: add to an open PR only if it is for the same lecture, otherwise open a new one.
   - If the working branch's PR has merged, restart the branch from `main` first.
   - If an earlier lecture's PR is still open, put the new lecture on its own branch (`claude/NN-topic`) cut from that PR's branch, so the README changes stack, and open its PR against `main`. Its diff shrinks to the new lecture alone once the earlier PR merges.

Only what Colab has saved to Drive is visible. Colab autosaves every few minutes; Ctrl/Cmd+S saves immediately.

## New notebooks

When the owner starts a lecture, create its notebook in the Drive folder with `create_file`: title `NN-topic.ipynb`, `contentMimeType` `application/vnd.google.colaboratory`, `disableConversionToGoogleType` true, and the content of a blank nbformat-4 notebook with one empty code cell. Give the owner the returned Colab link (`viewUrl`) in chat.

Notebooks the owner creates in Colab land in `Colab Notebooks`, and the Drive connector cannot move files it did not create. Either the owner moves them into the `nn-zero-to-hero` folder, or Claude creates the notebook in the first place.
