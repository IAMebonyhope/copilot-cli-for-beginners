# Plan: Add "mark as read" toggle command to the book app

## Problem
The book app's `BookCollection` class already has a `mark_as_read()` method and the `Book` dataclass has a `read: bool` field, but no CLI command exposes this functionality. The user wants a toggle command that can mark books as read **or** unread.

## Approach
Add minimal changes across three files following existing patterns.

## Todos

### 1. Add `mark_as_unread()` method to `BookCollection` (`books.py`)
- Mirror the existing `mark_as_read()` method but set `book.read = False`
- Keeps API symmetrical and consistent

### 2. Add `handle_read()` CLI handler (`book_app.py`)
- Prompt user for the book title (matching `handle_remove()` pattern)
- Look up the book, toggle its read status (if currently read → unread, if unread → read)
- Print confirmation with the new status
- Handle book-not-found case with a friendly message

### 3. Register the `read` command in `main()` dispatcher (`book_app.py`)
- Add `elif command == "read"` branch calling `handle_read()`

### 4. Update `show_help()` (`book_app.py`)
- Add `read` command with description: "Toggle read/unread status"

### 5. Add tests for `mark_as_unread()` and toggle behavior (`tests/test_books.py`)
- `test_mark_book_as_unread()` — mark read book as unread
- `test_mark_book_as_unread_invalid()` — attempt on nonexistent book

### 6. Run existing tests to verify no regressions

## Files to modify
- `samples/book-app-project/books.py` — add `mark_as_unread()` method
- `samples/book-app-project/book_app.py` — add handler, dispatcher entry, help text
- `samples/book-app-project/tests/test_books.py` — add unread tests

## Notes
- This is an **educational sample app**, so changes should stay simple and beginner-friendly.
- No new dependencies needed.
- The CLI handler will use both `mark_as_read()` and `mark_as_unread()` to toggle, keeping the model API clean.
