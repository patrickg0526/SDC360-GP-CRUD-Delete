# SDC360 Guided Practice 4.3: CRUD Application - Deleting

Patrick Gonzalez | SDC360 Web Application Development

This guided practice starts with the completed Create/Read Booklist application from Guided Practice 4.2 and adds the
ability to **Delete** a book.

## Changes made
- `node-backend/routes/book.routes.js`: new `DELETE /api/delete-book/:id` route that removes the book with
  `Book.findByIdAndDelete()` and sends a JSON response.
- `src/app/service/crud.service.ts`: new `DeleteBook(id)` method that calls the API.
- `src/app/components/books-list/*`: new **Action** column with a **Delete** button on each row. `onDelete()` calls
  the service and reloads the list after the delete is confirmed.
- `src/app/app-routing.module.ts`: delete-book route entry from the tutorial (no separate component is needed).

## Run it
```
cd mean-crud-booklist/node-rest-api
npm install
cd ..
npm install
npm start
```
Then open http://localhost:4200

## Screenshots
1. Book list showing the Delete button on each book (including the book with my name as the author)

![Delete buttons](screenshot_1_books_list_with_delete_buttons.png)

2. Book list after deleting the book with my name as the author

![After delete](screenshot_2_books_list_after_delete.png)
