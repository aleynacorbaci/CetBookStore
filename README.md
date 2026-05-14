# CetBookStore Assignment

## Assignment: Book Image Update and Resize

### What I implemented

- Displayed the current book image on the Edit page.
- Added image upload support to the Edit page.
- If the user uploads a new image, the old image is deleted and replaced.
- If the user does not upload a new image, the previous image remains.
- Uploaded images wider than 1024px are resized automatically.
- Images are stored inside `wwwroot/images`.

---

## Technologies

- ASP.NET Core MVC
- Entity Framework Core
- PostgreSQL
- ImageSharp

---

## How to run the project locally

```bash
dotnet restore
dotnet ef database update
dotnet run
```

Then open:

```text
http://localhost:5232
```

---

## Database

This project uses Entity Framework Core with PostgreSQL.

---

## Screenshots

### Books List Page

![Books List](screenshots/home_page_book_list.png)

---

### Edit Page With Current Image

![Edit Page](screenshots/edit_page.png)

---

### Edit Page Image Upload

![Edit Page 2](screenshots/edit_page_2.png)

---

### Resize Proof

Original uploaded image size:

```text
2000x3000
```

Saved image size after upload:

```text
1024x1536
```

![Resize Proof](screenshots/img_size_changed.png)

---

### Original Large Image

![Original Image](screenshots/img_original_size.png)