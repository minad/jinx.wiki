Emacs's builtin ispell (a spell-checker interface) has a "LocalWords"
feature: this feature allows to mark some words as "known" in a
buffer. This is done by adding the "LocalWords: " keyword within the
file and following it with space-separated words as in:

```
My text with no spelling mystac

LocalWords:  mystac
```

In this buffer, ispell will not report any error on the word "mystac" in the first line because the last one says this word is fine.

Such "LocalWords" lines are added automatically by `ispell-word` when pressing `A` for "Accept for this session".

The rest of the page describes how to make jinx read and write ispell's LocalWords.

## Make jinx read from ispell's LocalWords

jinx defines `jinx-local-words` and `jinx--session-words` that we have
to fill with words from ispell's LocalWords. Here is the code to do
that:

```emacs
(defun my/jinx-ispell-localwords ()
  "Return a string of ispell's local words.

Those are the words following `ispell-words-keyword' (usually
\"LocalWords\") in the current buffer."
  (require 'ispell)
  (save-excursion
    (goto-char (point-min))
    (cl-loop while (search-forward ispell-words-keyword nil t)
             collect (string-trim (buffer-substring-no-properties (point) (line-end-position))) into result
             finally return (mapconcat #'identity result " "))))

(defun my/jinx-add-ispell-localwords ()
  "Add ispell's local words to `jinx-local-words'."
  (let ((ispell-localwords (my/jinx-ispell-localwords)))
    (setq jinx-local-words (concat jinx-local-words ispell-localwords))
    (setq jinx--session-words (append jinx--session-words (split-string ispell-localwords)))))
```

## Make jinx write to ispell's LocalWords

You might want jinx to insert unknown words after the LocalWords:
keyword instead of populating the `jinx-local-words` variable. This
can be done with:

```emacs
(defun my/jinx-save-as-ispell-localword (save key word)
  "Save WORD using ispell's `ispell-words-keyword'.
If SAVE is non-nil save, otherwise format candidate given action KEY."
  (if save
      (progn
        (ispell-add-per-file-word-list word)
        (add-to-list 'jinx--session-words word)
        (setq jinx-local-words
              (string-join
               (sort (delete-dups
                      (cons word (split-string jinx-local-words)))
                     #'string<)
               " ")))
    (jinx--save-action key word "File")))

(map-put! jinx--save-keys ?* #'my/jinx-save-as-ispell-localword)
```
